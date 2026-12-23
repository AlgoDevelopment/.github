---
id: quickstart
type: guide
title: Quickstart
description: What this repository is for, and which page answers which question.
tags: [start]
links:
  - rel: references
    to: which-text-is-shown
  - rel: references
    to: forms-and-outline
  - rel: references
    to: change-a-default
verified:
  - by: openwiki/0.11.0
    at: 2026-12-23T01:55:05.803Z
sources:
  - id: openwiki-source-0aeddce65581d6a58022a434
    resource: repo://.github/land.toml
  - id: openwiki-source-50c251477709076c0303a510
    resource: repo://.github/workflows/daily.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "coding-agent", at: "2026-12-22T12:31:18.691Z" }
---

# Quickstart

This repository holds text, and no program. It has two jobs:

- **The public profile.** GitHub shows `profile/README.md` on the organisation's own page.
- **The defaults.** GitHub uses the contributing guide, the code of conduct, the security policy, the support page, the issue forms and the pull request outline in every repository of the organisation that has none of its own.

Nothing here is released. A change is live as soon as it is on the main branch, in every repository that uses the defaults.

A change gets there through a pull request. Two workflows check it, have Claude review it, and merge it if the checks pass and the review approves it. The workflows are for this repository alone.

## Which page answers what

| To know | Read |
| --- | --- |
| why a repository shows this text, or a different one | [Which text a repository shows](which-text-is-shown.md) |
| what the issue forms ask, and what the pull request outline is for | [Issue forms and the pull request outline](forms-and-outline.md) |
| how to change a file without breaking it somewhere else | [Change a default safely](change-a-default.md) |
| how a change is checked, reviewed and merged | [From the pull request to the merge](change-a-default.md#from-the-pull-request-to-the-merge) |

## The files

| Place | What is there |
| --- | --- |
| `profile/` | the organisation's public profile page |
| the top of the repository | the default texts that people read: contributing, conduct, security, support |
| `.github/ISSUE_TEMPLATE/` | the issue forms, and the settings of the page that offers them |
| `.github/pull_request_template.md` | the outline that fills a new pull request |
| `.github/workflows/` | the workflows for this repository alone: one checks a change, one reviews and merges it, and `daily.yml` checks the main branch once a day |
| `.github/land.toml` | the settings for an agent that has a change reviewed and merges it from its session, when the workflow could not |
| `AGENTS.md` | the rules for agents that work in this repository |

The [README](../README.md) says what each of the default texts is for. The texts themselves are the rules: this wiki explains how they work together and does not repeat them.

## Three things to remember

1. The default texts appear in other repositories, so every link in them is a full address.
2. Everything here is public from the moment it is pushed, on any branch.
3. Licences are not shared this way. Each repository has its own licence files.
