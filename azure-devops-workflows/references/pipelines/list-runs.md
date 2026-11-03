# List pipeline runs or builds

Use when asked to find recent executions by pipeline, branch, status, or result.

1. Confirm organization, project, pipeline type, and any requested filters. Resolve the definition ID with [List pipelines](list-pipelines.md) if needed.
2. Query a bounded set of runs:

   ```bash
   az pipelines runs list --pipeline-ids <pipeline-id> --top 10 \
     --org <organization-url> --project <project> --output table

   az pipelines build list --definition-ids <definition-id> --top 10 \
     --org <organization-url> --project <project> --output table
   ```

   Add supported `--branch`, `--status`, or `--result` filters when the request specifies them.
3. Check IDs, pipeline/definition, branch, status, result, and queued time. Use [Inspect a run](inspect-run.md) for one execution.

Done when the results match the requested scope and filters, or no matches are found. This workflow is read-only.
