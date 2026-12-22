---
id: change-a-default
type: guide
title: Change a default safely
description: What to check before and after a change to a text that many repositories show.
tags: [defaults, how-to]
links:
  - rel: depends-on
    to: which-text-is-shown
  - rel: relates-to
    to: forms-and-outline
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T12:31:18.691Z
sources:
  - id: openwiki-source-7ddd532074a33ef91da2f06e
    resource: repo://.github/ISSUE_TEMPLATE/bug_report.yml
  - id: openwiki-source-a3ef188491b69d9ba48062e2
    resource: repo://.github/ISSUE_TEMPLATE/config.yml
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-cde19dd319803f87cdd94078
    resource: repo://SUPPORT.md
generated: { by: "coding-agent", at: "2026-12-22T12:31:18.691Z" }
---

# Change a default safely

A change here appears in every repository that has no file of its own, as soon as it is on the main branch. There is no test and no release in between. So the care goes in before the merge, and a short look comes after it.

## Before the change

1. **Is it true everywhere?** A default is read in repositories of every kind, forks included. If a sentence is true of one repository only, put it in that repository. [Which text a repository shows](which-text-is-shown.md) says how its own file takes over.
2. **May the public read it?** Everything is public from the push, on any branch, and stays in the history. So read the text before you push it. Commit messages and the names of branches are public too.
3. **Is it said elsewhere as well?** Several texts link to each other. The table at the end of [Issue forms and the pull request outline](forms-and-outline.md) says which ones belong together.

## While you write

- **Write every link in full,** starting with `https://`. A link such as `SECURITY.md` works here and leads nowhere in the repository that shows the text. The files that only this repository shows, such as its README, may use short links.
- **Point to the repository at hand in words,** such as "the repository's README". The text cannot know where it is shown.
- **Keep the name and the place of a file.** GitHub finds a default by its name. A file in another folder can win over the one that is there, or be ignored.
- **Keep the `id` of a field in a form** unique in that form, and keep the indentation of the file. GitHub does not offer a form that it cannot read.

## Before the merge

Check that each form is still valid YAML:

```sh
python3 -c 'import sys, yaml; [yaml.safe_load(open(f)) for f in sys.argv[1:]]' .github/ISSUE_TEMPLATE/*.yml
```

It needs PyYAML, and prints nothing when all is well. It does not know GitHub's own rules for forms. GitHub lists the [common mistakes](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/common-validation-errors-when-creating-issue-forms), and can show such an error when you save or view the form on GitHub.

## After the merge

Open the [page for a new issue](https://github.com/AlgoDevelopment/.github/issues/new/choose) and see that both forms are offered. A form with a mistake in it is missing there.

If something is wrong, revert the change by a new pull request. Every repository then shows the earlier text again.

## Add another default

GitHub has a [list of the files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) that work as defaults. A file that is not on the list is not shown in other repositories. After you add one, name it in the table of the [README](../README.md).
