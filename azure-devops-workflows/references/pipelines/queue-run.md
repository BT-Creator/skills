# Queue a pipeline run or build

Use when asked to manually start a pipeline run or classic build.

1. Confirm the exact pipeline/definition, organization, project, and requested branch. Queueing starts work and may consume agents or deploy; require an explicit request. Use a commit ID only when the user specifies one.
2. Queue the requested type:

   ```bash
   az pipelines run --id <pipeline-id> --branch "<branch-ref>" \
     --org <organization-url> --project <project> --output json

   az pipelines build queue --definition-id <definition-id> --branch "<branch-ref>" \
     --org <organization-url> --project <project> --output json
   ```

   Add `--commit-id <commit-sha>` only when the request targets a specific commit. Pass runtime parameters or variables only when requested and confirmed; never expose secret values in commands or output.
3. Capture the returned run/build ID, then read it with [Inspect a run](inspect-run.md).

Done when the intended run is queued and its ID, pipeline, branch, and initial status are verified. Report queue failures without retrying blindly.
