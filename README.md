# Autonomous AI Project

This repository is powered by autonomous AI agents managed via [caasHarness](https://github.com/SeboKnt/caasHarness).

---

## 🚀 Setup for New Repositories

When you create a new repository from this template (public or private), enable the AI Agent in **2 simple steps directly in your browser** (no terminal or local scripts needed):

### 1. Authorize this Repository
1. Go to your GitHub profile: **Settings ➔ Applications ➔ Installed GitHub Apps** (or directly via [github.com/settings/installations](https://github.com/settings/installations)).
2. Click **Configure** next to your AI Agent App (`gcloud-ai-swarm`).
3. Under **Repository access**, add this repository to the selected list and click **Save**.

### 2. Ready to Work!
Create an issue in this repository:
- **`ai:task`**: Runs directly and freely on the GitHub Actions runner.
- **`ai-cloud-run`**: Dispatches the task to your Google Cloud Run container.

---

## 🤖 How the Agent Works

- **Atomic Tasks (Implementer Mode)**: If an issue is well-defined, the agent clones the branch, implements the code, runs test commands, creates a PR, squash-merges it into `main`, and closes the issue.
- **Complex Tasks (Architect Mode)**: If an issue is broad, the agent plans the task, breaks it down into sub-issues labeled `ai:task`, and coordinates parallel agent runs.
