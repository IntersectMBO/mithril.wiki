# Foreword

This file contains the **Mithril Project Charter**, including but not limited to coding standards and best practices when contributing.

# Core Team Golden Rules
1. Systematically tag `breaking change` or `manual-deployment` Issues and/or PRs.
1. Plan migrations: a/ with other teammates if support is needed and b/ run them locally or in a specific environment before merging.
1. Merging code is  **not allowed** from **Monday to Thursday after 5pm CET, on Friday after 12pm CET and during the week-end**.
1. When merging a PR, a teammate must make sure that the merge is successfully deployed, and escalate with other teammates if needed.
1. Teammates should be able to connect to the Mithril networks machines and operate runbooks processes.
1. Apply the following [Pull Request Guidelines](https://github.com/IntersectMBO/mithril/wiki/Pull-Request-Guidelines)

# External Contributor Process
1. Express your interest in contributing by commenting on an issue labeled [good first issue](https://github.com/IntersectMBO/mithril/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue+%3Awave%3A%22). A core team member will then assign you to the ticket.
2. **Wait until you are assigned** before starting to work on the issue. Do not open a Pull Request for an issue that is assigned to someone else.
3. Create **your fork** of the **main repository** [here](https://github.com/IntersectMBO/mithril/fork).
4. Setup **your fork** to run the CI workflow:
>  - Configure GitHub Actions: 
>    - Enable `Allow all actions and reusable workflows` in **your fork** `Settings / Actions / General / Actions permissions`.
>    - Enable `Read and write permissions` in **your fork** `Settings / Actions / General / Workflow permissions`.
>  - Configure Code Security: 
>    - Enable `Dependency graph` in **your fork** `Settings / Security / Code security and analysis`.
5. Create and push a new branch in **your fork** with your code proposal.
6. Create a draft Pull Request in **your fork** from your branch.
7. This will trigger the run of the CI workflows in the GitHub Actions of **your fork**:
>  - You have complete control on the jobs run in **your fork** (e.g. restart them if they fail, ...).
>  - You don't need to wait for approval from the Core team to run the CI.
8. Enrich your Pull Request until it is ready to be reviewed by the Core Team. On new pushes to your branch, new runs of the CI workflows will be triggered automatically. Make sure that the CI is all green before moving to the next step.
9. Create a Pull Request on the **main repository** from your branch, following the [Pull Request Guidelines](https://github.com/IntersectMBO/mithril/wiki/Pull-Request-Guidelines) and the Pull Request template.
10. Wait for a member of the Core Team to run the CI for your PR.
11. If the CI is all green, your PR will be reviewed and eventually merged.

> [!IMPORTANT]
> External contributions must also follow the [External Contributors](https://github.com/IntersectMBO/mithril/wiki/Pull-Request-Guidelines#external-contributors) and [AI-Assisted Contributions](https://github.com/IntersectMBO/mithril/wiki/Pull-Request-Guidelines#ai-assisted-contributions) rules.
> A Pull Request that does not follow them may be closed without review.

# Coding Standards

## Rust

* Use [rustfmt](https://github.com/rust-lang/rustfmt) to format the code before submitting a commit.

* Use [clippy](https://github.com/rust-lang/rust-clippy) to lint the code before submitting a commit, with no warnings for all the features of the modified crates.

> Why
>
> It helps the team keep a clean and neat codebase and straightforward commits diffs

# Git

## Commit message format

Here are seven rules for great git commit messages:

1. Separate subject from body with a blank line

2. Limit the subject line to 50 characters (soft limit)

3. Capitalize the subject line

4. Do not end the subject line with a period

5. Use the imperative mood in the subject line and suffix with ticket number if applicable

6. Wrap the body at 72 characters (hard limit)

7. Use the body to explain what and why vs. how

> Why
>
> Git commit messages are our only source of why something was changed the way it was changed. So we better make the readable, concise and > detailed (when required).

_Thanks to the Hydra team for these Git guidelines! [Hydra Wiki](https://github.com/input-output-hk/hydra-poc/wiki/Coding-Standards)_

## Pull Request

The complete conventions are described in the [Pull Request Guidelines](https://github.com/IntersectMBO/mithril/wiki/Pull-Request-Guidelines).

Here are the rules we tend to apply when using PR:

1. Name your branches properly: for example `username/branch-that-does-something`

2. Prefer PR over main branch commit (they are reserved for very low impact updates and should used with parcimony)

3. Prefer **Rebase and Merge** than **Create a merge commit**

4. Prefer multiple atomic commits (it will facilitate the reviews)

5. Make sure the CI is all green 🟢 and that there's no lint warnings (such as the one from clippy for Rust)

6. Ask for reviewers (caution, they may depend on the modified directories): **1** approval is the general rule, wait for **2** or more if the impact is high

> Why
>
> Code reviews are important to share knowledge and to deliver better software quality!



