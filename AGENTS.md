# AGENTS.md

Instructions for coding agents (Claude, Codex) working in this repo. See README.md for what the app does and DECISIONS.md for why.

## Working here

- Python 3.11+. Standard library only, except `anthropic` for circle review extraction. Ask before adding a dependency.
- Run tests with `python3 -m unittest`. Keep them passing.
- Vote outcomes come from `movie_night/rules.py`, which is plain deterministic code. Don't move vote logic into an LLM call.
- Secrets live only in Railway variables (LINQ_TOKEN, TMDB_TOKEN, ANTHROPIC_API_KEY, OMDB_API_KEY, MNA_CHAT_ID). Never hard-code or log them.
- Be polite to Letterboxd: keep the one-page-a-second, once-a-day crawl limits.
- No piracy or leak sources for films, ever.

## Review guidelines

Claude writes the code here; a second model reviews every PR. Reviewers: flag real problems, not style.

- Bugs first: wrong logic, off-by-one, unhandled None/empty cases, wrong return types, broken error paths.
- Anything that would leak a secret, API key, phone number or personal data into the repo, logs or a commit.
- Tests: new behavior needs a test; a changed test must still test something real. Never accept a skipped or deleted test that hides a failure.
- Changes outside what the PR says it does.
- Keep comments short and actionable. Mark each as must-fix or nit. Skip pure formatting nits.
- This repo is public. Phone numbers, chat ids and session logs must never land in it.
- Watch the vote rules (medal points, vetoes, tie-breaks) closely: a change there changes household outcomes.
- Flag new outbound calls that could run up API cost (Anthropic, OMDb, TMDB) or break rate limits.
