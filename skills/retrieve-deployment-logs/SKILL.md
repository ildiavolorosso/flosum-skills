---
name: retrieve-deployment-logs
description: >
  Builds the direct link to the logs of a Flosum DevOps validation or deployment.
  Use this skill when a user asks for the logs of a validation, deployment, quick deploy,
  or rollback, or asks where to find them. The logs are available at a URL but are not
  shown in the Flosum UI.
---

## When to use

Use this skill in the following situations:

1. A user asks for the logs of a validation or deployment.
2. A user asks where to find the logs of a validation or deployment, or why they cannot see them in the UI.

Do not use this skill to explain why a deployment failed or to summarize its results. Use the deployment and activity tools directly for that, then offer the log link from this skill as a follow-up.

## Defaults

- Topology: `569`. Assume all DevOps commands run in topology 569 unless the user names another topology.
- Log URL pattern: `https://devops-us.flosum.app/branches/{branchnumber}/activities/{activitynumber}/logs`

## Tools

The following MCP tools are used in this workflow:

1. `list_branches` finds the branch id when the user gives a branch name.
2. `list_deployments` lists validations and deployments for a branch and returns each deployment's job id.
3. `get_deployment` returns the job id and source branch of one deployment.
4. `list_activities` finds Validate or Deploy activities when the user gives a time range or status instead of a branch.
5. `get_activity` confirms the activity's type, status, source branch, and timing.

If multiple MCP servers expose tools with identical names, identify the appropriate server and use its tools consistently throughout the workflow.

## Output rules

- Always tell the user that the logs are available at a URL, not in the Flosum UI.
- Build the link only from ids returned by the tools. Never guess or invent a branch or activity id.
- `{branchnumber}` is the id of the source branch of the validation or deployment.
- `{activitynumber}` is the activity (job) id of the validation or deployment, not the Salesforce deployment id.

## Workflow

1. Identify the validation or deployment the user means. Collect any of: branch name or id, activity or job id, deployment type (validate or deploy), target organization, and date.
2. Use topology `569` unless the user specifies another topology.
3. Resolve the ids:
   - If the user gives an activity id, call `get_activity` to confirm it is a Validate, Deploy, Quick Deploy, or Rollback activity and to read its source branch id.
   - If the user gives a branch, call `list_branches` to get its id if needed, then `list_deployments` with that branch id. Filter by `deploymentTypes` when the user said validation or deployment. Use the most recent match unless the user named a specific run.
   - If the user gives only a time range or status, call `list_activities` with `types` set to `Validate` and/or `Deploy` and the matching filters.
4. If more than one run matches and the user did not say which, list the candidates (type, status, target organization, completion time) and ask which one, or give a link for each.
5. Build the link by substituting the branch id and activity id into the URL pattern.

## Output requirements

Reply with:

1. A reminder that the logs are available at a URL but not in the Flosum UI.
2. The link, for example `https://devops-us.flosum.app/branches/1234/activities/56789/logs`.
3. One line describing the run: type, status, source branch, target organization, and completion time.

## Error handling

- If the activity cannot be found, say so and ask for the branch name or activity id. Do not build a link.
- If the activity is not a validation or deployment, tell the user its actual type and ask whether they still want the link.
- If the source branch id is missing from the activity, look it up with `get_deployment` or `list_deployments`. If it is still missing, say so instead of building a partial link.
- If a tool call fails, report the failure. Never claim a link is valid without the ids that back it.
