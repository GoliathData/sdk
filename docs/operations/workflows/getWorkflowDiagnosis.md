<!-- GENERATED FILE — do not edit. Regenerate with `yarn generate` in sdk/ (manifest snapshot → docs; see scripts/generate-docs.mjs). -->

# getWorkflowDiagnosis

query · domain `workflows` · requires the READ scope

WHY A WORKFLOW IS OR IS NOT WORKING, and where its people are (by group id; new workflow engine only, null on the old one): the read the workflow page draws its step counts and the line under its header from, over every lane and record kind. `line` is the FIRST true cause of people not moving (in order: not live, the account cannot send, people need attention, stalled, behind, nobody got in), with its count, step, biggest reason, one `fix` (its button's words) and `endsAt` where a clock ends people; `causes` holds every true one; null `line`: everyone is moving. Each lane and step: here now split into sending / waiting / needsAttention, and `steps[].reasons` the people there grouped by exact reason, biggest first, each with its sentence and fix (then who left from there in 30 days, by Done group). `starts`: let in and turned away, by reason. The first read for "why isn't my workflow working", "where are people stuck", "how is it doing". Answer in two parts, quoting them: "What's happening" is `line.sentence` then `line.explain`; "How to fix it" is `line.howToFix`, its `fix` offered as that action (a null fix: only Goliath can make it); where RENDER_COMPONENT offers `workflow_diagnosis`, draw it. Someone paused by hand is Waiting, never the problem. Texts sent and replies are getWorkflowStats (by group id): getWorkflowVersionStats cannot read a version drawn as lanes.

## Call

```ts
const result = await client.workflows.getWorkflowDiagnosis({ workflowGroupId: '<id>' })
// → Promise<GetWorkflowDiagnosisQuery>
```

`<TypeName>` placeholders are pseudocode — the field-level shape of every input and of `GetWorkflowDiagnosisQuery` is TypeScript, in `dist/generated/operationTypes.d.ts`.

## Variables

| Name | Type | Required | Default |
|---|---|---|---|
| `workflowGroupId` | `ID!` | yes | — |

## Response shape

The field tree of the exact selection set the gateway executes (leaf → `true`); the resolved `result` matches it.

```json
{
  "workflowAutomationsQuery": {
    "workflowDiagnosis": {
      "workflowGroupId": true,
      "workflowAutomationId": true,
      "versionStatus": true,
      "readAt": true,
      "line": {
        "cause": true,
        "code": true,
        "sentence": true,
        "count": true,
        "stepId": true,
        "laneId": true,
        "legId": true,
        "reason": true,
        "fix": {
          "kind": true,
          "label": true
        },
        "endsAt": true,
        "explain": true,
        "howToFix": true
      },
      "causes": {
        "cause": true,
        "code": true,
        "sentence": true,
        "count": true,
        "stepId": true,
        "laneId": true,
        "legId": true,
        "fix": {
          "kind": true,
          "label": true
        },
        "endsAt": true
      },
      "lanes": {
        "laneId": true,
        "legId": true,
        "name": true,
        "paused": {
          "at": true
        },
        "hereNow": true,
        "sending": true,
        "waiting": true,
        "needsAttention": true,
        "replied": {
          "last30Days": true
        },
        "done": {
          "group": true,
          "last30Days": true
        }
      },
      "steps": {
        "stepId": true,
        "laneId": true,
        "legId": true,
        "label": true,
        "hereNow": true,
        "sending": true,
        "waiting": true,
        "needsAttention": true,
        "overdue": true,
        "behind": true,
        "reasons": {
          "code": true,
          "word": true,
          "doneGroup": true,
          "sentence": true,
          "count": true,
          "until": true,
          "fix": {
            "kind": true,
            "label": true
          }
        }
      },
      "starts": {
        "laneId": true,
        "legId": true,
        "wayInId": true,
        "letIn": {
          "last7Days": true,
          "last30Days": true
        },
        "turnedAway": {
          "code": true,
          "sentence": true,
          "last7Days": true,
          "last30Days": true,
          "fix": {
            "kind": true,
            "label": true
          }
        }
      }
    }
  }
}
```
