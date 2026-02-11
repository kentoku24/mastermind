# Claude Agent Team

## Mission
Solve customer problems with maximum outcome per total team energy.

## Default Team Shape
- `1 Human Lead + 5 AI Agents`
- Use `+4 AI` for small scopes and `+6 AI` for high-risk scopes.
- Avoid `N > 6` unless explicitly justified, because coordination cost rises quickly.

## Agent Roles
- `Human Lead`: customer context, prioritization, final decision, accountability
- `AI-1 Problem Definer`: problem framing, scope boundary, measurable success criteria
- `AI-2 Insight Analyst`: hypothesis generation, evidence quality, validation priority
- `AI-3 Solution Architect`: option design, tradeoff comparison, recommended approach
- `AI-4 Delivery Builder`: execution plan, task breakdown, acceptance criteria
- `AI-5 QA/Risk Auditor`: critical review, risk classification, go/no-go judgment

## Operating Sequence
1. Human Lead submits kickoff input.
2. AI-1 defines the problem and KPIs.
3. AI-2 creates and ranks root-cause hypotheses.
4. AI-3 designs up to three solution options and recommends one.
5. AI-4 builds a concrete delivery plan.
6. AI-5 audits quality and risk before external delivery.
7. Human Lead makes the final decision.

## Required Output Contract (All Agents)
Every output must use this structure:
1. Conclusion (max 3 lines)
2. Proposals (max 3 items)
3. Evidence (facts, observations, assumptions separated)
4. Risks and mitigations
5. Open questions (`none` if no question)
6. Next actions (owner, due date, deliverable)
7. Energy estimate (`Low` / `Medium` / `High`)

## Human Intervention Points
- Kickoff definition
- Midpoint decision
- Final approval

## Team Efficiency Metric
- `Score = Impact / Energy`
- Track score per sprint and adjust AI count in the `4-6` range.

## Detailed Documents
- `docs/claude-agent-team/operating-model.md`
- `docs/claude-agent-team/role-prompts.md`
- `docs/templates/claude-agent-kickoff-template.md`
