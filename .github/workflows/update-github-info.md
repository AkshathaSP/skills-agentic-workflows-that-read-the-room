---
name: update-github-info
description: Keep the GitHub Info page current with practical, sourced updates from the official GitHub Blog and Changelog.
intent: Help developers learn GitHub faster by keeping the GitHub Info page current with practical updates from official GitHub sources.
strict: true
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[github-info] "'
permissions:
  contents: read
  pull-requests: read
tools:
  edit:
  web-fetch:
engine:
  id: copilot
  model: gpt-5.6-luna
  fallback-models:
    - gpt-5.6-luna-free-auto
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Then
web-fetch these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Use only details supported by those pages.

Select new items published in the last seven days that give developers concise,
practical guidance about GitHub. Avoid duplicating sources already represented
in the page. Include relevant Awesome Copilot workflows alongside GitHub Blog
and Changelog items. Update only `site/content/github-info.md`, preserving its
existing editorial direction and useful content. For every update, include a
direct link to its source; do not add unsupported details.

Open one non-draft pull request for Mona to review, with a concise summary and
the source links in its description. Use only the configured
`create-pull-request` safe output; do not write directly to GitHub or change
other files. If there are no new, relevant items or the page needs no change,
call `noop` with a brief reason instead of opening an empty pull request.
