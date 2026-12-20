# GitHub Actions automation setup

The workflow in `.github/workflows/automation.yml` checks the static site on pushes to `main`, pull requests, and manual runs. It also sends notifications for failed checks, completed pull-request runs, manual runs, and completed deployments. This repository has no package manifest, dependencies, or build script, so the workflow records those steps as not applicable and checks `script.js` with Node.js.

## Add AgentRing secrets

In the repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

- `AGENTRING_WEBHOOK_URL` — your AgentRing endpoint or relay URL.
- `AGENTRING_API_KEY` — the API key for that endpoint.

The workflow reads both values only from GitHub Actions encrypted secrets and sends the API key as a Bearer authorization header. If either secret is missing, it skips the notification and writes a warning to the Actions log. No AgentRing credentials or privileged calls are added to the portfolio frontend.

## Run a manual test

Open the repository’s **Actions** tab, select **Repository automation**, choose **Run workflow**, select the `main` branch, and start the run. The notification includes the repository, branch, short commit SHA, workflow status, summary, and run URL.
