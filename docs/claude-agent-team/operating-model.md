# Claude Agent Team Operating Model

## Objective
Maximize customer outcome while minimizing total team energy.

## Team Size Policy
- Baseline: `1 Human + 5 AI`
- Small, low-risk scope: `1 Human + 4 AI`
- Complex, high-risk scope: `1 Human + 6 AI`
- Require explicit justification for any additional agent.

## Workflow
1. `Define`: AI-1 converts symptoms to a clear problem statement.
2. `Diagnose`: AI-2 generates root-cause hypotheses and validation plan.
3. `Design`: AI-3 produces up to three solution options and recommends one.
4. `Deliver`: AI-4 converts the recommendation into an executable plan.
5. `Audit`: AI-5 stress-tests logic, risk, and feasibility.
6. `Decide`: Human Lead marks each option as `Decide`, `Defer`, or `Discard`.

## Governance Rules
- No proposal without evidence and risk.
- No external delivery without AI-5 audit.
- No more than three alternatives per agent output.
- Ambiguity must be captured as explicit open questions.

## Decision Framework (Human Lead)
- `Decide`: implement now
- `Defer`: pending additional validation
- `Discard`: do not proceed

Decision rationale must explicitly cover:
- Customer value
- Time-to-value
- Cost/effort
- Risk profile

## Energy-Aware Execution
- Force structured handoffs to reduce context-switch overhead.
- Keep human intervention to three gates only:
  - kickoff
  - midpoint
  - final approval
- Limit parallel work to items that do not depend on unresolved assumptions.

## KPI and Score Tracking
Track per sprint:
- Customer outcome KPI completion rate
- Rework rate
- Decision cycle time
- Delivery lead time
- Incident count after delivery

Compute:
- `Impact`: weighted KPI improvement
- `Energy`: weighted human + AI effort units
- `Score = Impact / Energy`

If score declines for two consecutive sprints:
1. reduce active AI count by one, or
2. tighten role boundaries and handoff format, then
3. re-measure in next sprint

## Customer Delivery Gate
Before any external submission:
1. AI-5 result must be `Go` or `Conditional Go` with closed conditions.
2. Human Lead signs off final package.
