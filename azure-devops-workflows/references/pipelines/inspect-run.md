# Inspect a pipeline run

Use when asked for one pipeline run's status, result, source branch, commit, or logs.

1. Confirm organization, project, run/build ID, and pipeline type.
2. Read the execution:

   ```bash
   az pipelines runs show --id <run-id> \
     --org <organization-url> --project <project> --output json

   az pipelines build show --id <build-id> \
     --org <organization-url> --project <project> --output json
   ```

3. Verify the ID, pipeline/definition, source branch and commit, status, result, and timestamps. For job or task logs, open that execution in Azure DevOps; summary output may not contain full logs.

Done when the requested execution details are verified. This workflow is read-only; use [Cancel a build](cancel-build.md) only when cancellation is explicitly requested.
