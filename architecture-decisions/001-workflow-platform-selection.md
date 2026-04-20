# ADR 001: Workflow Platform Selection - Windmill over n8n and Airflow

## Status
Accepted

## Context
We need a modern workflow automation platform to replace aging StackStorm infrastructure. The platform must support:

- **Visual workflow design** - Enable non-expert users to create automation workflows
- **Infrastructure automation** - Execute Ansible playbooks and system administration tasks
- **Enterprise RBAC** - Control access to workflows, resources, and execution permissions
- **Production deployment** - Containerized, scalable, observable
- **Developer experience** - Low friction for creating new automation capabilities
- **Open source** - No vendor lock-in, community support, cost control

### Key constraints:
- Must include RBAC without requiring enterprise licensing
- Must integrate cleanly with Ansible (agentless infrastructure automation)
- Must support both visual workflows and code-based scripting
- Must be production-ready for enterprise deployment

## Decision Drivers

### 1. RBAC Requirements
Enterprise production deployment requires:
- Role-based access control (admin, developer, operator, viewer)
- Resource-level permissions (who can execute which workflows)
- Workspace/namespace isolation for multi-tenancy
- Audit logging for compliance

### 2. User Experience
- Visual workflow builder for low-friction automation creation
- Ability to create reusable components (similar to StackStorm actions)
- Clear execution history and observability
- Minimal learning curve for platform consumers

### 3. Integration Flexibility
- Execute Ansible playbooks programmatically
- Support for multiple languages (Python, Bash, etc.)
- API-first architecture for extensibility
- Webhook support for event-driven workflows

### 4. Operational Requirements
- Kubernetes-native deployment
- Horizontal scalability
- PostgreSQL for state persistence
- Observable (logs, metrics, traces)

## Options Considered

### Option 1: n8n
**Pros:**
- Exceptional visual workflow UI (best-in-class UX)
- 400+ pre-built integrations
- Active community and ecosystem
- Docker/K8s deployment ready
- Self-hosted option available

**Cons:**
- **RBAC only in Enterprise edition** (~$500-1000/month minimum)
- Community edition lacks user management
- Would require external auth/permission layer
- Not designed for infrastructure automation use cases

**Verdict:** Eliminated due to RBAC licensing cost and additional complexity

---

### Option 2: Apache Airflow
**Pros:**
- Industry standard for workflow orchestration
- Built-in RBAC in open source
- Massive community and ecosystem
- Battle-tested at scale (Airbnb, Netflix, etc.)
- Kubernetes Executor for scalability

**Cons:**
- **DAG-focused** - Designed for scheduled data pipelines, not ad-hoc workflows
- Steep learning curve for non-engineers
- Python code-first approach (less visual)
- Heavier operational overhead
- UI focused on monitoring, not workflow creation

**Verdict:** Excellent for data engineering, over-engineered for infrastructure automation

---

### Option 3: Windmill
**Pros:**
- **RBAC included in open source** (workspaces, groups, permissions)
- Visual workflow builder + code editor (hybrid approach)
- Multi-language support (Python, TypeScript, Go, Bash, SQL)
- Resource management with granular permissions
- Built-in secret management
- Auto-generated UIs for scripts
- Approval flows for sensitive operations
- Audit logging out of the box
- Modern, developer-friendly UX
- Active development and community growth

**Cons:**
- Smaller community than Airflow
- Fewer pre-built integrations (build custom scripts)
- Newer project (less battle-tested)

**Verdict:** Best fit for infrastructure automation with enterprise RBAC requirements

## Decision

**Selected: Windmill**

Windmill provides the optimal balance of:
1. **Enterprise features in OSS** - RBAC, audit logs, approval flows without licensing costs
2. **Developer experience** - Visual workflows + code flexibility
3. **Infrastructure automation fit** - Python/Bash scripts calling Ansible naturally
4. **Production readiness** - K8s deployment, PostgreSQL backend, scalability

## Implementation Approach

### Phase 1: Core Platform (Weeks 1-2)
- Deploy Windmill on Kubernetes
- Configure PostgreSQL for persistence
- Set up workspace and basic RBAC
- Create initial Ansible integration scripts

### Phase 2: Workflow Library (Weeks 3-4)
- Build reusable Ansible-backed scripts (compute, storage, networking)
- Create example workflows demonstrating common patterns
- Implement secret management for SSH keys, credentials
- Add approval flows for destructive operations

### Phase 3: Production Hardening (Weeks 5-6)
- Configure observability (metrics, logs, traces)
- Implement backup/restore procedures
- Document runbooks and operational procedures
- Performance testing and tuning

## Architecture Pattern

```
User Interface (Windmill UI)
         ↓
    RBAC Layer (Workspaces, Groups, Permissions)
         ↓
  Windmill Workers (Execute scripts)
         ↓
    Python Scripts (Ansible wrapper)
         ↓
  Ansible Execution (Playbooks, ad-hoc)
         ↓
    Target Infrastructure (SSH)
```

## Consequences

### Positive
- ✅ Full RBAC without licensing costs
- ✅ Can start simple, scale complexity as needed
- ✅ Modern, maintainable codebase
- ✅ Demonstrates evaluation of emerging tools
- ✅ Clear migration path from StackStorm patterns
- ✅ Production-ready security model from day one

### Negative
- ⚠️ Smaller community than Airflow (fewer StackOverflow answers)
- ⚠️ Need to build integrations vs. pre-built (n8n advantage)
- ⚠️ Less enterprise adoption proof points

### Mitigations
- Comprehensive documentation and ADRs compensate for smaller community
- Building custom integrations demonstrates platform engineering skills
- Active Windmill development addresses maturity concerns

## Validation Criteria

Success metrics after 30 days:
- [ ] 5+ reusable Ansible-backed scripts created
- [ ] 3+ end-to-end workflows demonstrating different patterns
- [ ] RBAC configured with 3 role types (admin, developer, operator)
- [ ] Deployed on Kubernetes with HA PostgreSQL
- [ ] Documentation complete (architecture, runbooks, ADRs)
- [ ] Demo-ready for portfolio/interview discussions

## References
- [Windmill Documentation](https://www.windmill.dev/docs)
- [Windmill RBAC Guide](https://www.windmill.dev/docs/core_concepts/roles_and_permissions)
- [n8n vs Windmill comparison](https://www.windmill.dev/docs/compared_to/n8n)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)

## Metadata
- **Date**: January 2026
- **Author**: JT
- **Status**: Accepted
- **Supersedes**: StackStorm-based workflow automation
- **Related ADRs**: 
  - ADR 002: Ansible Integration Pattern
  - ADR 003: RBAC Implementation Strategy
