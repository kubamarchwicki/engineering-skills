# The Branch Guard

Part of subagent-driven-development. Follow it in Setup before your first
edit or implementer dispatch. Implementers commit on the branch you are on.

Honor your human partner's choice of branch or worktree. If they chose
isolation and still need to set up a worktree, name `$using-git-worktrees`
in Codex or `/using-git-worktrees` in Claude and stop for that stage.
Otherwise use the chosen checkout, or the current branch for inline work.

Run `git branch --show-current` in the execution worktree. If it prints
`main` or `master`, proceed there only if your human partner explicitly
chose that branch for implementation. If the choice is still open, ask where
to work and wait before editing files or dispatching an implementer. Name
the execution branch in your final message.
