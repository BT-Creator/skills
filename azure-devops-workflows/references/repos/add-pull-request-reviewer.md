# Add a pull request reviewer

Use when asked to add a named person or group as an optional Azure Repos PR reviewer.

1. Inspect the PR and list its current reviewers with `az repos pr reviewer list --id <pr-id> --org <organization-url> --output json`. Resolve and confirm the exact user or group identity; ask if the display name is ambiguous.
2. If that identity is already optional, report it as already satisfied. If it is required, ask before changing its status. Otherwise add it as optional:

   ```bash
   az repos pr reviewer add --id <pr-id> \
     --reviewers "<user-or-group>" \
     --required false \
     --org <organization-url> --output json
   ```

3. Read the reviewer list again and verify the exact identity is present with `isRequired: false`. Use [Set a required PR reviewer](set-required-pull-request-reviewer.md) for required reviewers.

Done when the exact requested reviewer is present as optional. The `--required false` flag makes the requested status explicit.
