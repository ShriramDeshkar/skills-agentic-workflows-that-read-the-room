---
name: update-github-info
description: Keep the GitHub Info page current with practical guidance from official GitHub updates.
intent: Keep Mona's GitHub Info site current with practical developer guidance from official GitHub Blog and Changelog sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
checkout: {}
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch: {}
  github:
    toolsets: [pull_requests]
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch both:

- https://github.blog/latest/
- https://github.blog/changelog/

Identify only recent, verified updates that are useful to developers and not
already covered by the page. Keep any additions short and practical, preserve
the page's existing structure, and cite the relevant GitHub Blog or Changelog
source with a link.

Edit only `site/content/github-info.md`. If neither source has a relevant new
update, the evidence is insufficient, or an open pull request already proposes
the same change, call `noop` with a brief reason. If a required source or file
cannot be accessed, report the task as incomplete rather than guessing.

For a substantive update, use the configured `create-pull-request` safe output
to open one non-draft pull request for Mona to review. Include a concise title
and explain the change and its official source. Do not write directly to the
default branch or use any other direct GitHub write mechanism.
