# pr-audit

A long-context pull request code review runner powered by **SubQ Savant 1.4** (`openai/responses/subq-savant-1.4`) via SubQ's Responses API and Qodo's open-source PR-Agent CLI—configured with a **2,000,000-token context window** so full multi-file diffs and surrounding repository context are analyzed without truncation.

## How SubQ Savant 1.4 Is Used
1. **Responses API Integration (`configuration.toml`):** Routes LiteLLM calls to `openai/responses/subq-savant-1.4` at `https://subq.ai` with `max_model_tokens = 2000000`.
2. **Un-Truncated PR Analysis (`savant_pr_review.md`):** Evaluates pull request diffs, test coverage, security risks, and review effort across entire multi-file changesets in a single pass.

## Setup
```powershell
python -m venv venv
.\venv\Scripts\activate
pip install "pr-agent[github]"

\$env:CONFIG__MODEL = "openai/responses/subq-savant-1.4"
\$env:OPENAI__KEY = "your_subq_api_key"
\$env:OPENAI__API_BASE = "https://subq.ai"
\$env:GITHUB__USER_TOKEN = "your_github_token"

python -m pr_agent.cli --pr_url https://github.com --output savant_pr_review.md review
```
