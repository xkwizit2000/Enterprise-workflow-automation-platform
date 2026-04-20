# ADR 002: Ansible Integration Pattern

## Status
Accepted

## Context

Windmill workers need to execute Ansible playbooks and ad-hoc commands against target infrastructure. The integration pattern must support:

- **Dynamic target selection** - Users specify hosts/groups via workflow parameters
- **Credential management** - SSH keys, vault passwords, sudo credentials
- **Output handling** - Structured results returned to Windmill for workflow decisions
- **Error handling** - Ansible failures must be catchable in workflows
- **Idempotency** - Workflows should be safely re-runnable
- **Auditability** - All Ansible executions must be logged

## Decision Drivers

### 1. Execution Models
How should Windmill trigger Ansible?
- **Direct subprocess** - Call `ansible-playbook` from Python script
- **Ansible Runner** - Use ansible-runner library for programmatic control
- **AWX/Tower API** - Enterprise Ansible with job templates
- **Custom API wrapper** - Thin service between Windmill and Ansible

### 2. Credential Flow
How do credentials reach Ansible?
- Windmill resources (secrets) → Python script → Ansible
- Must support SSH keys, username/password, vault passwords
- No credentials in code or logs

### 3. Output Structure
Ansible output must inform workflow logic:
- Success/failure status
- Changed resources count
- Stdout/stderr for debugging
- Structured data (facts, registered variables)

### 4. Inventory Management
How are target hosts defined?
- Static inventory files
- Dynamic inventory from workflow parameters
- Cloud provider dynamic inventory (AWS, Azure)

## Options Considered

### Option 1: Direct `subprocess.run()` with `ansible-playbook`

```python
import subprocess
import json

def run_playbook(playbook_path, inventory, extra_vars):
    cmd = [
        'ansible-playbook',
        playbook_path,
        '-i', inventory,
        '--extra-vars', json.dumps(extra_vars),
        '--json'
    ]
    
    result = subprocess.run(cmd, capture_output=True, text=True)
    return {
        'returncode': result.returncode,
        'stdout': result.stdout,
        'stderr': result.stderr
    }
```

**Pros:**
- Simple, no dependencies
- Direct control over ansible-playbook flags
- Easy to debug

**Cons:**
- Output parsing complexity
- Limited programmatic control
- No built-in artifact management
- Manual handling of credentials

---

### Option 2: Ansible Runner Library

```python
import ansible_runner

def run_playbook_with_runner(playbook, inventory, extra_vars):
    r = ansible_runner.run(
        private_data_dir='/tmp/ansible-runner',
        playbook=playbook,
        inventory=inventory,
        extravars=extra_vars,
        suppress_output_file=False
    )
    
    return {
        'status': r.status,  # successful, failed, timeout
        'rc': r.rc,
        'stats': r.stats,
        'events': [e for e in r.events],
        'stdout': r.stdout.read()
    }
```

**Pros:**
- Structured output (events, stats)
- Better artifact management
- Programmatic access to play/task events
- Used by AWX under the hood

**Cons:**
- Additional Python dependency
- More complex than subprocess
- Requires private_data_dir management

---

### Option 3: AWX/Ansible Tower API

```python
import requests

def trigger_awx_job(template_id, extra_vars, credentials):
    response = requests.post(
        f'{AWX_URL}/api/v2/job_templates/{template_id}/launch/',
        json={'extra_vars': extra_vars},
        auth=(AWX_USER, AWX_TOKEN)
    )
    
    job_id = response.json()['job']
    # Poll for completion
    return wait_for_job(job_id)
```

**Pros:**
- Enterprise-grade with built-in RBAC
- Job templates pre-defined and tested
- Comprehensive audit logging
- Centralized credential management

**Cons:**
- Requires AWX infrastructure (complexity++)
- Two RBAC systems to manage (Windmill + AWX)
- Overhead for simple use cases
- Adds another failure point

## Decision

**Selected: Ansible Runner Library (Option 2) with staged approach**

### Rationale

Ansible Runner provides the best balance for our needs:

1. **Structured output** - Events and stats objects enable complex workflow logic
2. **Production-ready** - Used by AWX, battle-tested
3. **Credential flexibility** - Supports multiple auth methods programmatically
4. **Right complexity level** - More than subprocess, less than AWX
5. **Migration path** - Can move to AWX later if needed without changing workflows

### Staged Implementation

**Stage 1: Ad-hoc Commands (Simple)**
Use ansible-runner for single module execution:
```python
ansible_runner.run(
    module='shell',
    module_args='df -h',
    host_pattern='webservers'
)
```

**Stage 2: Playbook Execution (Medium)**
Execute pre-written playbooks with dynamic variables

**Stage 3: Dynamic Playbook Generation (Advanced)**
Generate playbooks on-the-fly from workflow parameters

## Implementation Architecture

### Windmill Script Structure

```python
# Windmill Script: ansible_shell_executor.py
"""
Execute shell command on remote hosts via Ansible

Requires:
- ansible_runner library
- SSH credentials in Windmill resources
"""

import ansible_runner
import json
from typing import Dict, List

def main(
    hosts: str,  # "webserver1.example.com" or "webservers" group
    command: str,
    ssh_key: str,  # Windmill resource
    become: bool = False,
    timeout: int = 300
) -> Dict:
    """
    Execute shell command on target hosts
    
    Returns:
        {
            'status': 'successful' | 'failed' | 'timeout',
            'hosts': {
                'host1': {'stdout': '...', 'stderr': '...', 'rc': 0},
                'host2': {...}
            },
            'summary': {'ok': 2, 'failed': 0, 'unreachable': 0}
        }
    """
    
    # Create temporary inventory
    inventory = {
        'all': {
            'hosts': [h.strip() for h in hosts.split(',')]
        }
    }
    
    # Write SSH key to temp file (ansible-runner handles cleanup)
    ssh_key_path = write_temp_key(ssh_key)
    
    # Configure runner
    runner_config = {
        'private_data_dir': '/tmp/ansible-runner',
        'module': 'shell',
        'module_args': command,
        'host_pattern': hosts,
        'inventory': inventory,
        'ssh_key': ssh_key_path,
        'timeout': timeout,
        'verbosity': 1
    }
    
    if become:
        runner_config['become'] = True
    
    # Execute
    r = ansible_runner.run(**runner_config)
    
    # Parse results
    return parse_runner_output(r)


def parse_runner_output(runner) -> Dict:
    """Convert ansible-runner output to Windmill-friendly structure"""
    
    results = {
        'status': runner.status,
        'hosts': {},
        'summary': {
            'ok': 0,
            'failed': 0,
            'unreachable': 0,
            'changed': 0
        }
    }
    
    # Parse host results from events
    for event in runner.events:
        if event['event'] == 'runner_on_ok':
            host = event['event_data']['host']
            results['hosts'][host] = {
                'stdout': event['event_data'].get('res', {}).get('stdout', ''),
                'stderr': event['event_data'].get('res', {}).get('stderr', ''),
                'rc': event['event_data'].get('res', {}).get('rc', 0),
                'changed': event['event_data'].get('res', {}).get('changed', False)
            }
            results['summary']['ok'] += 1
            
        elif event['event'] == 'runner_on_failed':
            host = event['event_data']['host']
            results['hosts'][host] = {
                'error': event['event_data'].get('res', {}).get('msg', 'Unknown error'),
                'rc': event['event_data'].get('res', {}).get('rc', 1)
            }
            results['summary']['failed'] += 1
    
    return results


def write_temp_key(key_content: str) -> str:
    """Write SSH key to temp file with correct permissions"""
    import tempfile
    import os
    
    fd, path = tempfile.mkstemp(prefix='ansible-key-')
    os.write(fd, key_content.encode())
    os.close(fd)
    os.chmod(path, 0o600)
    
    return path
```

### Windmill Workflow Example

```yaml
# Example workflow using the ansible_shell_executor script

Flow: System Health Check
├─ Script: ansible_shell_executor
│  Input:
│    hosts: "prod-web-*"
│    command: "df -h /"
│    ssh_key: $res:prod_ssh_key
│  
├─ Branch: Check Disk Usage
│  Condition: previous_result.hosts[*].stdout contains ">90%"
│  
│  ├─ TRUE → Script: send_alert (PagerDuty)
│  └─ FALSE → Script: log_success (Datadog)
```

### Resource Configuration

Windmill resources for Ansible credentials:

```json
// Resource: prod_ssh_key
{
  "resource_type": "ssh_private_key",
  "value": "-----BEGIN OPENSSH PRIVATE KEY-----\n...",
  "description": "Production SSH key for Ansible automation"
}

// Resource: ansible_vault_password  
{
  "resource_type": "password",
  "value": "vault_password_here",
  "description": "Ansible vault password for encrypted variables"
}

// Resource: prod_inventory
{
  "resource_type": "json",
  "value": {
    "webservers": ["web1.prod.local", "web2.prod.local"],
    "databases": ["db1.prod.local"]
  },
  "description": "Production inventory"
}
```

## Error Handling Pattern

```python
def main(hosts, command, ssh_key):
    try:
        result = run_ansible(hosts, command, ssh_key)
        
        # Check for failures
        if result['summary']['failed'] > 0:
            raise Exception(
                f"Ansible failed on {result['summary']['failed']} hosts. "
                f"Details: {json.dumps(result['hosts'])}"
            )
        
        # Check for unreachable
        if result['summary']['unreachable'] > 0:
            raise Exception(
                f"{result['summary']['unreachable']} hosts unreachable"
            )
        
        return result
        
    except ansible_runner.exceptions.AnsibleRunnerException as e:
        # Runner-level failure (can't execute at all)
        raise Exception(f"Ansible runner error: {str(e)}")
    
    except Exception as e:
        # Catch-all for unexpected errors
        raise Exception(f"Unexpected error in Ansible execution: {str(e)}")
```

Windmill workflows can catch these exceptions and:
- Retry with exponential backoff
- Route to error handling branch
- Trigger alerts
- Log to external systems

## Playbook Execution Pattern

For more complex scenarios, execute full playbooks:

```python
# Windmill Script: ansible_playbook_executor.py

def main(
    playbook_name: str,  # "deploy_app.yml"
    inventory: str,      # "production" or JSON inventory
    extra_vars: dict,    # Dynamic variables
    ssh_key: str
) -> Dict:
    """Execute Ansible playbook"""
    
    playbook_path = f"/opt/ansible/playbooks/{playbook_name}"
    
    # Validate playbook exists
    if not os.path.exists(playbook_path):
        raise FileNotFoundError(f"Playbook not found: {playbook_path}")
    
    r = ansible_runner.run(
        private_data_dir='/tmp/ansible-runner',
        playbook=playbook_path,
        inventory=parse_inventory(inventory),
        extravars=extra_vars,
        ssh_key=write_temp_key(ssh_key)
    )
    
    return {
        'status': r.status,
        'stats': r.stats,
        'plays': parse_plays(r),
        'artifacts': r.artifacts_dir  # For accessing generated files
    }
```

## Directory Structure

```
/opt/ansible/
├── playbooks/
│   ├── deploy_application.yml
│   ├── provision_server.yml
│   ├── backup_database.yml
│   └── rollback_deployment.yml
├── roles/
│   ├── common/
│   ├── webserver/
│   └── database/
├── inventory/
│   ├── production.yml
│   ├── staging.yml
│   └── development.yml
└── group_vars/
    ├── all.yml
    └── production.yml
```

Windmill scripts reference these playbooks, keeping:
- **Ansible logic** in version-controlled playbooks
- **Workflow orchestration** in Windmill
- **Clear separation of concerns**

## Observability

### Logging Strategy

```python
import logging

logger = logging.getLogger(__name__)

def main(hosts, command, ssh_key):
    logger.info(f"Starting Ansible execution on hosts: {hosts}")
    logger.info(f"Command: {command}")
    
    result = run_ansible(hosts, command, ssh_key)
    
    logger.info(f"Ansible completed with status: {result['status']}")
    logger.info(f"Summary: {result['summary']}")
    
    if result['summary']['failed'] > 0:
        logger.error(f"Failed hosts: {result['hosts']}")
    
    return result
```

Windmill captures these logs in the execution UI, providing full traceability.

### Metrics (Future Enhancement)

```python
# Send metrics to Datadog/Prometheus
from windmill import metrics

metrics.increment('ansible.executions.total')
metrics.histogram('ansible.execution.duration', duration_ms)
metrics.increment(f'ansible.status.{result["status"]}')
```

## Security Considerations

1. **Credential Storage**
   - SSH keys stored as Windmill encrypted resources
   - Never log credentials
   - Temp keys cleaned up after execution

2. **Privilege Escalation**
   - `become` flag explicitly required
   - Logged in audit trail
   - Can require approval flow in Windmill

3. **Command Injection Prevention**
   ```python
   # Don't allow arbitrary shell in command field
   ALLOWED_COMMANDS = ['systemctl', 'service', 'docker', 'kubectl']
   
   if command.split()[0] not in ALLOWED_COMMANDS:
       raise ValueError(f"Command not in allowlist: {command}")
   ```

4. **Network Segmentation**
   - Windmill workers run in specific subnet
   - Firewall rules limit SSH access
   - Bastion/jump host pattern if needed

## Migration Path from StackStorm

StackStorm action → Windmill script mapping:

| StackStorm Pattern | Windmill Equivalent |
|-------------------|---------------------|
| `st2 run ansible.playbook` | `ansible_playbook_executor` script |
| StackStorm sensor | Windmill webhook trigger |
| StackStorm chain | Windmill flow |
| StackStorm datastore | Windmill resources/state |
| StackStorm RBAC | Windmill workspaces/permissions |

## Consequences

### Positive
- ✅ Structured, parseable Ansible output
- ✅ Production-ready error handling
- ✅ Clear credential management
- ✅ Reusable script patterns
- ✅ Observable and auditable

### Negative
- ⚠️ Requires ansible-runner Python package in Windmill workers
- ⚠️ Temporary file management overhead
- ⚠️ Learning curve for ansible-runner API

### Mitigations
- Include ansible-runner in Windmill Docker image
- Implement cleanup hooks for temp files
- Provide well-documented example scripts

## Success Criteria

- [ ] Execute ad-hoc shell commands on remote hosts
- [ ] Run playbooks with dynamic extra_vars
- [ ] Handle success/failure in workflow logic
- [ ] Secure credential passing (no leaks in logs)
- [ ] Execution time < 5 seconds overhead vs direct ansible
- [ ] Full audit trail of all Ansible executions

## References
- [Ansible Runner Documentation](https://ansible-runner.readthedocs.io/)
- [Windmill Python Scripts](https://www.windmill.dev/docs/getting_started/scripts_quickstart/python)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

## Metadata
- **Date**: January 2026
- **Author**: JT
- **Status**: Accepted
- **Related ADRs**: 
  - ADR 001: Workflow Platform Selection
  - ADR 003: RBAC Implementation Strategy
