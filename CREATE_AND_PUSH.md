# Create a public GitHub repository and push this template (instructions)

Prerequisites:
- Git installed
- GitHub CLI (`gh`) installed and authenticated (`gh auth login`)

From your terminal run:

```bash
cd /path/to/python-github-github-actions-template
git init
git add .
git commit -m "Initial commit - GitHub Actions template"
# Create a public repo on GitHub and set 'origin' remote automatically:
gh repo create YOUR_GITHUB_USERNAME/example-gh-actions-template --public --source=. --remote=origin --push
```

This will create a public repository, push the code, and set the remote origin. After pushing, GitHub Actions workflows will run automatically for the `build-and-test` workflow on push. To generate a release with the `deploy` workflow:
- Create a tag and push it (e.g., `git tag v0.1.0 && git push origin v0.1.0`), OR
- Run the deploy workflow manually from the GitHub Actions UI (it is configured with `workflow_dispatch`).

Notes:
- The `deploy` workflow builds a wheel and uploads `dist/` as a zip asset to the created release.
- The GH Actions `GITHUB_TOKEN` is used to create the release and upload assets; no additional secret is needed for standard use.
