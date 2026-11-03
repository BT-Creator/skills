# List run artifacts

Use when asked which artifacts a pipeline run published.

1. Confirm organization, project, and exact run ID. If needed, use [List pipeline runs](list-runs.md) to identify the run.
2. List its artifacts:

   ```bash
   az pipelines runs artifact list --run-id <run-id> \
     --org <organization-url> --project <project> --output table
   ```

3. Verify the run ID and return the artifact names. Use [Download a run artifact](download-run-artifact.md) only if the user asks to download one.

Done when the artifact list for the requested run is confirmed. This workflow is read-only.
