# FitNotes.Docs
Documentation for FitNotes iOS app

## Preview and build

Install MkDocs with `python3 -m pip install mkdocs==1.6.1` in a virtual environment.
Run `mkdocs serve` for a local preview or `mkdocs build --strict` to generate `site/`.

## Publish to Azure App Service

The GitHub workflow builds on pushes to main. It publishes only the generated
site to the production app FitNotesDocumentation. Leave Deployment Center
disconnected to avoid creating a second workflow.

### One-time setup

1. In Azure, create a user-assigned managed identity for documentation deployments
   in the FitNotesDocumentation resource group. Under the identity's Federated
   credentials, add a GitHub Actions credential for organization EugeneUr,
   repository FitNotes.Docs, entity type Branch, branch main. Check the subject
   is `repo:EugeneUr/FitNotes.Docs:ref:refs/heads/main`.
2. On the **web app**, open Access control (IAM) and assign the identity
   Website Contributor scoped to this app.
3. In GitHub under Settings → Secrets and variables → Actions, add repository
   secrets AZURE_CLIENT_ID (identity client ID), AZURE_TENANT_ID (directory ID)
   and AZURE_SUBSCRIPTION_ID (subscription containing the web app).
4. Commit and push the workflow and documentation to main. Inspect the site
   artifact in GitHub Actions. Keep a copy of the current live site and any
   server configuration before the first deployment. Check the app serves
   index.html at the web root and doesn't require additional server files.

### Release

In GitHub Actions → FitNotes documentation → Run workflow, select main and
check **Publish the built site to production**. Verify the homepage, /explore/
and /workouts/ on the live site. To publish automatically on subsequent pushes
to main, set the Actions repository variable AZURE_AUTO_DEPLOY to `true`.
Delete that variable to return to manual releases.
