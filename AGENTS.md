# AGENTS.md — selballesteros-portfolio

Rules for any AI working in this repo (Codex, ChatGPT, Claude, others).

This repo is Sel's live portfolio site, **selballesteros.com**. Whatever lands on `main` goes live, so treat every push as publishing.

- **Plan first, build after Sel's OK.** When Sel asks for a change or a better option, describe the plan or the options and wait for her approval before editing pages.
- **Only facts Sel stated.** Never add claims about Sel's work, clients or businesses that her notes don't say. Prefer examples a technical reader can verify.
- **Keep it static.** Plain HTML, images and media; no build step. Check the page in a browser (desktop and mobile width) before pushing.
- **Branch:** `git pull --rebase origin main`, commit, `git push origin main`. Never force-push `main`.
- **Never commit secrets** (API keys, tokens, passwords) or private client or guest details. This repo is public.
- Log notable changes in the `sel-ai-logs` repo, following that repo's AGENTS.md / CLAUDE.md.
