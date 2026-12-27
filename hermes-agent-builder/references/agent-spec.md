# Agent specification template

Use this template before generating Hermes files. Keep it in the repository if it is useful to the project, or use it as an intermediate planning document when the project has another specification format.

```yaml
name: example-agent
purpose: >-
  One sentence describing the outcome the agent provides.
users:
  - primary user or system
capabilities:
  - capability stated as an observable behavior
inputs:
  - name: request
    description: Natural-language task from the user.
    required: true
outputs:
  - name: result
    description: Result returned to the caller.
tools:
  - name: tool-name
    purpose: Why this tool is needed.
    operations:
      - read
permissions:
  read: []
  write: []
  external_communication: []
constraints:
  - Do not expose secrets.
clarification_policy:
  - Ask when a missing detail changes safety or the output contract.
approval_policy:
  - Ask before an irreversible or externally visible action.
failure_policy:
  - Report the failed operation and preserve partial results.
success_criteria:
  - Observable criterion that a test can verify.
assumptions: []
```
