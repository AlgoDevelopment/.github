---
id: which-text-is-shown
type: concept
title: Which text a repository shows
description: How GitHub chooses between a repository's own file and the default from here, and where that surprises people.
tags: [defaults, github]
links:
  - rel: relates-to
    to: forms-and-outline
  - rel: relates-to
    to: change-a-default
verified:
  - by: openwiki/0.11.0
    at: 2026-12-23T01:55:05.803Z
sources:
  - id: openwiki-source-7ddd532074a33ef91da2f06e
    resource: repo://.github/ISSUE_TEMPLATE/bug_report.yml
  - id: openwiki-source-f8e8188abb602ea7e1d7b060
    resource: repo://.github/ISSUE_TEMPLATE/change_request.yml
  - id: openwiki-source-a3ef188491b69d9ba48062e2
    resource: repo://.github/ISSUE_TEMPLATE/config.yml
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-3a44815832a872f4778f822b
    resource: repo://SECURITY.md
  - id: openwiki-source-cde19dd319803f87cdd94078
    resource: repo://SUPPORT.md
generated: { by: "coding-agent", at: "2026-12-22T12:31:18.691Z" }
---

# Which text a repository shows

A repository of this organisation shows its own community file if it has one, and otherwise the file from here. Nothing is copied, so the default does not appear among the repository's files, in its history or in a clone.

GitHub decides for each kind of file separately. A repository can have a contributing guide of its own and still show the security policy from here.

```text
does the repository have a file of this kind?
  yes: its own file is shown
  no:  does this repository have one?
         yes: the file from here is shown
         no:  nothing is shown
```

Most of these files may stand in one of three places. GitHub looks in this order: the folder `.github/`, the top of the repository, the folder `docs/`. It uses the same order here. So a second `CONTRIBUTING.md` in the `.github/` folder of this repository would silently win over the one at the top.

## Where it works differently

**Issue forms come as a set.** As soon as a repository has one valid form or issue template, or only a `config.yml`, in its own `.github/ISSUE_TEMPLATE/` folder, GitHub ignores the whole set from here. A repository that wants one extra form has to bring the others too. The forms are described in [Issue forms and the pull request outline](forms-and-outline.md).

**The profile is not a default.** `profile/README.md` appears on the organisation's page only. No repository shows it.

**A licence is never a default.** GitHub does not take a licence from here, because the licence has to travel with the code. The licence files in this repository cover this repository.

**A workflow is never a default.** The files in `.github/workflows/` check, review and merge changes to this repository, and check its main branch once a day. `.github/land.toml` goes with them. No other repository gets them from here. [Change a default safely](change-a-default.md#from-the-pull-request-to-the-merge) says what they do.

**A fork shows the defaults too,** where it has no file of its own. So the contributing guide and the support page send people from a fork to the original project. The security policy does the same if the original project has the same problem.

## Visibility

The visibility of the other repository makes no difference to which text is shown. The repository that holds the defaults has to be public: GitHub takes none from a private one.

## When the wrong text appears

| What you see | Look at |
| --- | --- |
| the default, though the repository has a file | whether the file has the name and the place that GitHub expects, and is on the repository's default branch |
| an old text of a repository's own | its folder `.github/`, then its top, then `docs/`: the first one found is shown |
| no issue form at all | whether the repository has an `ISSUE_TEMPLATE` folder of its own, and whether the forms here are valid |

To change what every repository shows, change the file here: [Change a default safely](change-a-default.md). To change it for one repository, add a file to that repository.

GitHub describes the rule in [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).
