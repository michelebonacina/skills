# gl-and-tonic

Uses the GitLab CLI (`glab`) to work with merge requests, issues, CI/CD pipelines, releases, and project information on GitLab.com, GitLab Self-Managed, and GitLab Dedicated. Use plain `git` for local-only work.

## Usage

Make sure `glab` is installed and your checkout has a GitLab remote. Sign in to that host with `glab auth login --hostname HOST`, replacing `HOST` with the hostname from your remote. If your checkout has multiple GitLab remotes or a fork, specify the target project.

The agent can inspect existing resources without prompting and asks before creating remote content (including draft merge requests) or taking destructive actions. GitLab releases do not have a draft mode in `glab`; the agent can prepare release notes without publishing them.

## Example prompts

These are prompts for your agent, not shell commands.

### Merge requests and pipelines

```text
Use gl-and-tonic to show the diff and pipeline status for merge request !42.
Use gl-and-tonic to draft a merge request description from my branch and confirm the target project before opening it.
Use gl-and-tonic to explain why the latest pipeline failed on my branch.
```

### Issues and releases

```text
Use gl-and-tonic to list open issues labeled bug.
Use gl-and-tonic to prepare release notes for v1.0.0 without publishing a release.
```

[Installation](../../README.md#installation) · [Skill definition](SKILL.md)
