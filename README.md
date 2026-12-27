# FitNotes.Docs
Documentation for FitNotes iOS app

## Preview and build

Install MkDocs with `python3 -m pip install mkdocs==1.6.1` in a virtual environment.
Run `mkdocs serve` for a local preview or `mkdocs build --strict` to generate `site/`.

## Publish to Azure Static Web Apps

Each push to `main` runs **Azure Static Web Apps CI/CD**. The workflow runs
`mkdocs build --strict` and uploads only `site/` after a successful build.
To redeploy manually, open [GitHub Actions](https://github.com/EugeneUr/FitNotes.Docs/actions),
select **Azure Static Web Apps CI/CD** and run the workflow on `main`.

Pull requests targeting `main` run the build. Branches in this repository also
get a preview deployment that closes when the pull request closes. Forks only
run the build.

Keep the repository secret `AZURE_STATIC_WEB_APPS_API_TOKEN_CALM_MOSS_0B71F3910`
configured for deployment. After publishing, check the homepage, `/explore/`
and `/workouts/` on the static site.
