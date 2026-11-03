# Set a required pull request reviewer

Use when asked to add a reviewer as required or change an existing PR reviewer to required.

1. Confirm the PR and exact user or group identity. Resolve the identity to its Azure DevOps ID; ask when a display name matches multiple identities. Read current reviewers with `az repos pr reviewer list --id <pr-id> --org <organization-url> --output json`.
2. If the same identity already has `isRequired: true`, report it as already satisfied. Otherwise add or change that exact reviewer to required:

   ```bash
   az repos pr reviewer add --id <pr-id> \
     --reviewers "<user-or-group>" --required true \
     --org <organization-url> --output json
   ```

3. Read the reviewer list again and locate the reviewer by exact ID. Verify `isRequired: true`. Use the read-only reviewers endpoint if needed:

   ```http
   GET https://dev.azure.com/<organization>/<project>/_apis/git/repositories/<repository-id>/pullRequests/<pr-id>/reviewers?api-version=7.1
   ```

   If the identity is missing or `isRequired` is false, report the operation as unverified. Do not create a branch policy as a substitute; that changes requirements beyond this PR.

Done when the exact reviewer identity is present with `isRequired: true`. The CLI supports `--required true`; do not substitute a branch policy, and do not change votes or other reviewers.
