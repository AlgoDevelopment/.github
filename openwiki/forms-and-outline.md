---
id: forms-and-outline
type: reference
title: Issue forms and the pull request outline
description: What each issue form asks, which answers it insists on, and how the forms fit the other texts.
tags: [issues, pull-requests]
links:
  - rel: part-of
    to: which-text-is-shown
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T12:31:18.691Z
sources:
  - id: openwiki-source-7ddd532074a33ef91da2f06e
    resource: repo://.github/ISSUE_TEMPLATE/bug_report.yml
  - id: openwiki-source-f8e8188abb602ea7e1d7b060
    resource: repo://.github/ISSUE_TEMPLATE/change_request.yml
  - id: openwiki-source-a3ef188491b69d9ba48062e2
    resource: repo://.github/ISSUE_TEMPLATE/config.yml
  - id: openwiki-source-1e075575622e1a77a3dc46e6
    resource: repo://.github/pull_request_template.md
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-3a44815832a872f4778f822b
    resource: repo://SECURITY.md
  - id: openwiki-source-cde19dd319803f87cdd94078
    resource: repo://SUPPORT.md
generated: { by: "coding-agent", at: "2026-12-22T12:31:18.691Z" }
---

# Issue forms and the pull request outline

Somebody who opens a new issue is offered two forms, a link to the support page and an empty issue. A new pull request starts with an outline of three headings. A repository shows them unless it has its own, as [Which text a repository shows](which-text-is-shown.md) explains.

## The two forms

| Form | For | Answers that it insists on | Answers that may stay empty | Label |
| --- | --- | --- | --- | --- |
| Bug report | something that does not work as it should | what happened, the steps to reproduce it, the version or commit | the environment, an error message or log | `bug` |
| Suggest a change | a new feature or an improvement | what is needed, what is suggested | what else was considered | `enhancement` |

GitHub insists on the required answers in public repositories only. In a private repository the form can be sent without them. The log field shows its text as code, so nobody has to format it.

The bug report starts with a warning. A security problem does not belong in an issue, so the form points to the security policy, and it asks people to leave out passwords, keys and personal data.

**Labels.** GitHub adds a form's label only if the repository where the issue is opened has a label of that name. A new repository on GitHub normally has `bug` and `enhancement` from the start. If somebody deletes or renames one there, the form still works and the issue has no label.

## The page that offers them

`config.yml` decides two things: an empty issue is allowed, and there is a link to the support page for questions. Two other texts depend on the empty issue. The support page asks people to put a question in an issue, and there is no form for a question. The security policy, where the button for a private report is missing, asks the reporter for an issue that says only that there is something to report.

## The pull request outline

The outline has three headings: what changes and why, how it was checked, and the related issue. The first two match what the contributing guide asks of a pull request. If the guide or the outline changes, change the other as well.

The last heading has a hint inside a comment, which the reader of the pull request does not see. A line such as `Closes #12`, written under that heading, closes the issue when the pull request merges into the repository's default branch.

An outline is only a text to start from. GitHub does not check that the headings are filled in.

## The texts that belong together

| If you change | Look also at |
| --- | --- |
| how a security problem is reported | the security policy, the warning in the bug report, the contributing guide and the support page: each of the last three links to the first |
| where a question goes | the support page, and the link in `config.yml` |
| what a pull request must say | the contributing guide and the outline |
| which forms there are | the support page, which sends a bug or a suggestion to "the forms offered when you open an issue" |
