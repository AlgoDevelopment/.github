---
id: change-a-default
type: guide
title: Change a default safely
description: What to check before and after a change to a text that many repositories show, and how the change is reviewed and merged.
tags: [defaults, how-to]
links:
  - rel: depends-on
    to: which-text-is-shown
  - rel: relates-to
    to: forms-and-outline
verified:
  - by: openwiki/0.11.0
    at: 2026-12-23T01:55:05.803Z
sources:
  - id: openwiki-source-7ddd532074a33ef91da2f06e
    resource: repo://.github/ISSUE_TEMPLATE/bug_report.yml
  - id: openwiki-source-a3ef188491b69d9ba48062e2
    resource: repo://.github/ISSUE_TEMPLATE/config.yml
  - id: openwiki-source-0aeddce65581d6a58022a434
    resource: repo://.github/land.toml
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-50c251477709076c0303a510
    resource: repo://.github/workflows/daily.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-f317ee207e1653d2033c81a4
    resource: repo://CONTRIBUTING.md
  - id: openwiki-source-cde19dd319803f87cdd94078
    resource: repo://SUPPORT.md
generated: { by: "coding-agent", at: "2026-12-22T12:31:18.691Z" }
---

# Change a default safely

A change here appears in every repository that has no file of its own, as soon as it is on the main branch. There is no release in between, and a pull request merges by itself once its checks have passed and the review has approved it. So the care goes in before the pull request, and a short look comes after the merge.

## Before the change

1. **Is it true everywhere?** A default is read in repositories of every kind, forks included. If a sentence is true of one repository only, put it in that repository. [Which text a repository shows](which-text-is-shown.md) says how its own file takes over.
2. **May the public read it?** Everything is public from the push, on any branch, and stays in the history. Commit messages, the names of branches, pull requests, reviews, comments and the logs of the workflows are public too. So read the text before you push it. Before each push and each post, an agent also makes the three checks that [`AGENTS.md`](../AGENTS.md) links to.
3. **Is it said elsewhere as well?** Several texts link to each other. The table at the end of [Issue forms and the pull request outline](forms-and-outline.md) says which ones belong together.

## While you write

- **Write every link in full,** starting with `https://`. A link such as `SECURITY.md` works here and leads nowhere in the repository that shows the text. The files that only this repository shows, such as its README, may use short links.
- **Point to the repository at hand in words,** such as "the repository's README". The text cannot know where it is shown.
- **Keep the name and the place of a file.** GitHub finds a default by its name. A file in another folder can win over the one that is there, or be ignored.
- **Keep the `id` of a field in a form** unique in that form, and keep the indentation of the file. GitHub does not offer a form that it cannot read.

## Before the pull request

If you changed a form, check that it is still valid YAML:

```sh
python3 -c 'import sys, yaml; [yaml.safe_load(open(f)) for f in sys.argv[1:]]' .github/ISSUE_TEMPLATE/*.yml
```

It needs PyYAML, and prints nothing when all is well. It does not know GitHub's own rules for forms. GitHub lists the [common mistakes](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/common-validation-errors-when-creating-issue-forms), and can show such an error when you save or view the form on GitHub.

## From the pull request to the merge

Work on a branch, rebase it on `main`, and open a pull request. Never push to `main`. The pull request then goes through three steps:

1. **Checks.** `checks.yml` runs the shared checks. One of them reads every YAML file, so a form that is not valid YAML stops the pull request here. Like the command above, the checks do not know GitHub's own rules for forms.
2. **Review.** Once all checks have passed, `review-and-merge.yml` has Claude review the change.
3. **Merge.** If the review approves the change, the same workflow merges it by rebase.

GitHub shows the review as a check too, named `claude / review`, and the merge as `claude / merge`. The review is skipped for a draft and for a fork. A newer commit cancels it, and the next one starts. In every other case it fails unless the review approves the change, and then says why.

| What you see | What happens, or what to do |
| --- | --- |
| a check failed | There is no review and no merge. Mend the change and push it. If the check passes when you repeat it, run the job `review` again. |
| the review asks for changes | The findings are on the pull request. Mend them all and push once. The new commit is checked and reviewed again. |
| the pull request is a draft | It gets the checks. The review starts when you mark it ready. |
| the pull request comes from a fork | It gets the checks only. If its author is new here, these can wait until a person allows them to run. A person looks at it. |
| the workflow could not review, for example because the credit is used up | The agent that opened the pull request has it reviewed and merges it from its session, as [Review and merge from a session](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/land.md) describes. The tool `land.py` is not in this repository: clone the common repository to another place, and call `tools/land.py` there from inside the clone of this one. The settings are in `.github/land.toml`. One of them asks that the branch stands on the newest `main`. |
| the review approved the change, but GitHub refused the merge | The log of the job `merge` says `Not merged` and why. The same agent merges it from its session, with the same tool. |
| the review approved the change, and it still stays open | The log of the job `merge` says `Left open` and why, for example because of the label `hold`. |

[What stops a merge](https://github.com/AlgoDevelopment/agent-infrastructure-operations/blob/main/openwiki/shared-workflows.md#what-stops-a-merge) lists more cases, such as a conflict, and says what to do in each.

`checks.yml` and `review-and-merge.yml` are in `.github/workflows/`. They only call the [shared workflows](https://github.com/AlgoDevelopment/agent-infrastructure-operations#checks-review-and-merge) on the main branch of another repository. To change what is checked or how the review works, change the shared workflows. That changes it for every repository that calls them on that branch. The settings in `.github/land.toml` are the same as in the file of that name there, so change both.

## After the merge

A merge by the workflow starts no other workflow, so the checks do not run on `main` right after it. They run there once a day instead, started by `daily.yml`. If they fail there, no pull request shows it: look at the runs of `daily` on the page Actions. GitHub disables this workflow when nothing has happened here for 60 days, and somebody has to enable it again on the same page. The checks of a pull request go on without it.

Open the [page for a new issue](https://github.com/AlgoDevelopment/.github/issues/new/choose) and see that both forms are offered. A form with a mistake in it is missing there.

If something is wrong, revert the change by a new pull request. Once that has merged, every repository shows the earlier text again.

## Add another default

GitHub has a [list of the files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) that work as defaults. A file that is not on the list is not shown in other repositories. After you add one, name it in the table of the [README](../README.md).
