# .github

The AlgoDevelopment profile page, and the default community files for the organisation's repositories.

GitHub shows a file from here in any repository of the organisation that has no file of that kind of its own. A repository that needs something different adds its own copy, and that copy is used instead.

| File | What it is for |
| --- | --- |
| [`profile/README.md`](profile/README.md) | the organisation's public profile page |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | how to propose a change |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | how people treat each other here |
| [`SECURITY.md`](SECURITY.md) | how to report a vulnerability in private |
| [`SUPPORT.md`](SUPPORT.md) | where to ask a question |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | the forms offered for a new issue |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | the outline of a new pull request |

Two things to know before changing a file:

- **Links are written in full.** The same text appears in other repositories, where a relative link would lead nowhere.
- **Issue forms are replaced as a set.** A repository with any issue form of its own shows none of the forms from here.

[`openwiki/`](openwiki/quickstart.md) explains how GitHub chooses the text, what the forms ask and how to change a file safely. It is written from the files here, so it is not edited by hand.

Licences are not shared this way: each repository holds its own. GitHub's documentation lists [every file that is](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

The workflows in `.github/workflows/` are for this repository alone. They check a change, have Claude review it, and merge it, as [the shared workflows](https://github.com/AlgoDevelopment/agent-infrastructure-operations#checks-review-and-merge) say. A pull request from a fork gets the checks only, and a maintainer looks at it.

Everything here is public.

## Licence

Licensed under either of

- the Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE)), or
- the MIT licence ([LICENSE-MIT](LICENSE-MIT)),

at your option (SPDX: `MIT OR Apache-2.0`).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 licence, shall be dual licensed as above, without any additional terms or conditions.
