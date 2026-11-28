# github-copilot-course

[![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white)](https://github.com/features/copilot)
[![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/)
[![GitHub Codespaces](https://img.shields.io/badge/GitHub_Codespaces-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/features/codespaces)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](./LICENSE)

Hands-on, workflow-driven GitHub Skills course for developing with AI-powered code suggestions using GitHub Copilot and Visual Studio Code.

<p align="center"><img src="assets/quickstart-demo.svg" alt="GitHub Copilot Course Quickstart" width="760" /></p>

## 1-Line Quick Start

```bash
gh codespace create -r tranhoangtu-it/github-copilot-course
```

## What You'll Learn

- Configuring a prebuilt development container (`.devcontainer`) with GitHub Copilot inside GitHub Codespaces and VS Code
- Guiding Copilot through JavaScript implementation tasks using structured prompts and inline context
- Inspecting multi-suggestion alternatives in the Copilot Hub pane
- Refining function behavior with inline comments and natural-language specifications

## Course Workflow Architecture

```mermaid
flowchart LR
  Step0["0-welcome.yml (Start Course)"] --> Step1["1-copilot-extension (Codespaces + Devcontainer)"]
  Step1 --> Step2["2-copilot-extension.yml -> 2-skills-javascript (Generate Code)"]
  Step2 --> Step3["3-copilot-hub (Review Multiple Suggestions)"]
  Step3 --> Step4["4-copilot-comment (Prompt via Comments)"]
  Step4 --> Finish["X-finish.md (Completion)"]
```

## Modules

| Step | Instructions | Automated Workflow | Focus |
|---|---|---|---|
| 0 | `0-welcome.md` | `.github/workflows/0-welcome.yml` | Course setup & branch initialization |
| 1 | `1-copilot-extension.md` | `.github/workflows/1-copilot-extension.yml` | Configure Codespaces devcontainer with Copilot |
| 2 | `2-skills-javascript.md` | `.github/workflows/2-skills-javascript.yml` | Author JavaScript skills with Copilot completions |
| 3 | `3-copilot-hub.md` | `.github/workflows/3-copilot-hub.yml` | Compare alternative suggestions in Copilot Hub |
| 4 | `4-copilot-comment.md` | `.github/workflows/4-copilot-comment.yml` | Drive completions from structured code comments |
| Final | `X-finish.md` | — | Summary & next resources |

## Repository Structure

```text
github-copilot-course/
├── .github/
│   ├── steps/                  # Step-by-step learner prompts (0-welcome .. X-finish)
│   ├── workflows/              # GitHub Actions progression graders (0 .. 4)
│   └── dependabot.yml          # Automated GitHub Actions dependency updates
├── LICENSE
└── README.md
```

## Prerequisites

- A GitHub account with GitHub Codespaces access
- Visual Studio Code (desktop or browser via Codespaces)
- Active GitHub Copilot subscription (free tier or verified student/educator access)

## Quick Start

1. Fork or clone `tranhoangtu-it/github-copilot-course` to your GitHub account.
2. Open the repository in **GitHub Codespaces** or **VS Code** with the GitHub Copilot extension enabled.
3. Follow the automated issue instructions created by `.github/workflows/0-welcome.yml` or browse `.github/steps/` directly.

## License

See [LICENSE](./LICENSE) for details.
