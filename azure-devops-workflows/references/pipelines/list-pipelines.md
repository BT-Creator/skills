# List pipelines

Use when asked to find YAML pipelines or classic build definitions.

1. Confirm organization and project. If pipeline type is unknown, query both YAML pipelines and classic build definitions.
2. Narrow by name or repository where possible:

   ```bash
   az pipelines list --name "<name-or-prefix>" --top 50 \
     --org <organization-url> --project <project> --output table

   az pipelines build definition list --name "<name-or-prefix>" --top 50 \
     --org <organization-url> --project <project> --output table
   ```

   Omit `--name` only when the user asks for an unfiltered listing.
3. Return matching names, IDs, and whether each is a YAML pipeline or classic build definition. Inspect a selected definition with [Inspect a pipeline](inspect-pipeline.md).

Done when results are scoped to the requested organization/project and the target definition is identified, or no matches are found. This workflow is read-only.
