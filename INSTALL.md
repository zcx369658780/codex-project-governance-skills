# Install

Manual skill installation is recommended for v0.1.

## Repo-Level Install

Copy one or more folders from `skills/` into the target repository:

```text
sample-repo/
  .agents/
    skills/
      project-start-readonly-audit/
      runtime-slice-boundary/
```

Use repo-level installation when the workflow should apply only to one project.

## User-Level Install

Copy one or more folders from `skills/` into your user skills directory:

```text
~/.agents/skills/
  project-start-readonly-audit/
  evidence-closeout/
```

Use user-level installation when you want the same skills available across several repositories.

## Install One Skill

Install a single skill by copying only its folder. For example:

```text
skills/dirty-worktree-single-topic/ -> sample-repo/.agents/skills/dirty-worktree-single-topic/
```

## If Codex Does Not Detect the Skill

Restart Codex after copying the skill folders.

## Try It Safely First

Use a test repository before adding these skills to an important production repository.

## Catalog Status

This package does not claim inclusion in any official curated catalog.
