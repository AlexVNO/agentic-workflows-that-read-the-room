---
name: update-github-info
description: Draft source-backed updates for Mona's GitHub Info website.
intent: Help developers learn GitHub faster through current, practical GitHub Info content.
on:
  workflow_dispatch:
  schedule:
    - cron: "17 9 * * *"
permissions:
  contents: read
strict: true
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    reviewers: [mona]
    base-branch: main
    fallback-as-issue: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
drafting changes. Follow Mona's editorial guidance and avoid repeating content
that is already useful and current.

Use web fetch to review all three sources:

- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Select only recent updates that are useful to developers learning GitHub. Verify
claims against the source pages, keep summaries short and practical, and include
the relevant source link whenever an update comes from any of these sources.

Update only `site/content/github-info.md`, preserving its existing structure.
If none of the sources has a sufficiently useful update, or the page already
covers the relevant information, call `noop` with a brief reason instead of
opening an empty or duplicate pull request.

Use the configured `safe-outputs` `create-pull-request` output; do not write
directly to `main` or use another write mechanism. Keep the pull request focused
on the allowed content file.
