# Cancel a build

Use when asked to cancel a currently running Azure Pipelines build.

1. Inspect the exact execution and confirm its build ID and current status. Cancel only a running build; ask if the ID or target is ambiguous.
2. Cancel the requested build:

   ```bash
   az pipelines build cancel --build-id <build-id> \
     --org <organization-url> --project <project> --output json
   ```

3. Read the build again:

   ```bash
   az pipelines build show --id <build-id> \
     --org <organization-url> --project <project> --output json
   ```

   Verify it reached a canceled state.

Done when the requested running build is confirmed canceled. Cancellation cannot be undone; never cancel other runs or infer permission from a failed build.
