# gh-and-tonic

Uses the GitHub CLI (`gh`) to work with pull requests, issues, GitHub Actions, releases, and repository information. Use plain `git` for local-only work.

## Usage

Make sure `gh` is installed, you're signed in (`gh auth login`), and your checkout has a GitHub remote. If there are multiple possible targets, tell the agent which repository to use. The agent can inspect existing resources without prompting and asks for confirmation before publishing or taking destructive actions, such as opening an issue or merging a pull request.

## Example prompts

These are prompts for your agent, not shell commands.

### Issues

```text
Use the gh-and-tonic skill to list open issues and show me the details of issue #42.
Use the gh-and-tonic skill to create an issue titled "Login fails" describing the error I reported.
```

### Pull requests and CI

```text
Use the gh-and-tonic skill to create a draft pull request for my current branch, using the changes to draft its title and description.
Use the gh-and-tonic skill to show me the diff and CI status for pull request #42.
Use the gh-and-tonic skill to check the latest GitHub Actions runs and explain any failures.
Use the gh-and-tonic skill to merge pull request #42 using squash merge.
```

### Commit and push

A local commit uses ordinary `git`; the skill handles the GitHub-facing steps.

```text
Use the gh-and-tonic skill to commit my changes with a suitable message, push the branch, and open a pull request.
```

### Repository and releases

```text
Use the gh-and-tonic skill to summarize this GitHub repository and list its recent releases.
Use the gh-and-tonic skill to prepare a draft release for v1.0.0 with notes based on changes since the previous release.
```

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
