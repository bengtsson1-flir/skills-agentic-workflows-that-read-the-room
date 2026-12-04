---
name: update-github-info
description: Daily refresh of the GitHub Info page from the GitHub Blog, Changelog and Awesome Copilot workflows, proposed as a pull request for Mona to review.
intent: Keep site/content/github-info.md current with recent GitHub Blog, Changelog and Awesome Copilot workflow stories without publishing anything before Mona reviews it.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [default]
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: true
    if-no-changes: ignore
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Keep the GitHub Info page current with recent official GitHub news, and propose the change as a pull request for Mona to review. Never publish changes directly.

## Steps

1. Read `notes/mona-notes.md` and follow its editorial guidance (short, practical summaries; cite the GitHub Blog or Changelog as the source of each change).
2. Use web-fetch to read https://github.blog/latest/ and note the most relevant recent stories.
3. Use web-fetch to read https://github.blog/changelog/ and note the most relevant recent changes.
4. Use web-fetch to read https://awesome-copilot.github.com/workflows/ and note the most relevant Awesome Copilot workflows.
5. Read `site/content/github-info.md` and update it with the new information. Preserve its existing structure and editorial angle; refresh the "Recent GitHub Blog and Changelog stories worth watching" theme with the latest items, and mention notable Awesome Copilot workflows, each with its source link.
6. Edit only `site/content/github-info.md`.
7. Use the `create-pull-request` safe output to open a pull request. In the PR body, summarize what changed and list the source links, and state that it is ready for Mona's review.

## Guardrails

- Only use information from the three fetched pages and `notes/mona-notes.md`; do not invent stories or links.
- If the page already reflects the latest stories and no change is needed, call `noop` with a brief reason instead of opening a pull request.
- If a page cannot be fetched, call `report_incomplete` explaining which source was unavailable.
