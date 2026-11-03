# Inspect a pipeline

Use when asked to inspect an existing pipeline or build definition.

1. Confirm organization, project, pipeline type, and exact definition ID. Resolve names through [List pipelines](list-pipelines.md) if needed.
2. Read the definition:

   ```bash
   az pipelines show --id <pipeline-id> \
     --org <organization-url> --project <project> --output json

   az pipelines build definition show --id <definition-id> \
     --org <organization-url> --project <project> --output json
   ```

   Use the first command for YAML pipelines and the second for classic build definitions.
3. Verify the returned ID, name, repository, default branch, and YAML path or definition type as relevant. If asked to inspect YAML content, read the file from its source repository at the reported path.

Done when the requested definition details are confirmed. This workflow is read-only; YAML edits belong in the source repository.
