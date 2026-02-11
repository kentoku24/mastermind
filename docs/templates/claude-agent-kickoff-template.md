# Claude Agent Team Kickoff Template

Use this input for all role requests to keep context consistent.

```text
Project name: {{project_name}}
Customer: {{customer_name}}
Background: {{background}}
Current issue: {{current_issue}}
Target outcome: {{goal}}
Deadline: {{deadline}}
Constraints: {{constraints}}
Available data: {{available_data}}
Known risks: {{known_risks}}
Decision maker: {{decision_maker}}
Requested role: {{role_name}}
```

## Notes
- `Requested role` should be one of:
  - `Human Lead`
  - `AI-1 Problem Definer`
  - `AI-2 Insight Analyst`
  - `AI-3 Solution Architect`
  - `AI-4 Delivery Builder`
  - `AI-5 QA/Risk Auditor`
- If required input is unknown, mark it as `TBD` instead of guessing.
