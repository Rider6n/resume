# resume — older CV site (2024)

Older version of the owner's CV: `index.html` (CV page with a small chat widget), the CV as
`Gianluca_Tirrito_Concise_CV.docx` / `.pdf`, and `openai.php`. The current CV site is
`Rider6n/rider6n.github.io`: ask the owner before investing time here. The owner usually
writes in Italian: answer in Italian.

## Working from two computers

Start a session with `git pull`; at the end, offer to commit and push any change.

## How it works / known problems

- The chat widget in `index.html` POSTs to `openai.php`, which calls the OpenAI Chat Completions
  API (`gpt-3.5-turbo`, a retired model) with `OPENAI_API_KEY` from `.env` via `vlucas/phpdotenv`
  (`vendor/autoload.php`, not in the repo; there is no composer.json).
  It needs a PHP host: on GitHub Pages the chat cannot work.
- The ignore file is named `gitignore` **without the dot**, so Git ignores nothing. Rename it to
  `.gitignore` before adding any local config.
- **Security:** never commit `.env` or any API key (this repo is public). Never print values of
  secrets, including from git history.

## Rules

- Only facts the owner gives you for CV content; keep HTML, DOCX and PDF consistent.
