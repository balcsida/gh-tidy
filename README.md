# Github CLI Extension: Tidy

[Github CLI Extension](https://docs.github.com/en/github-cli/github-cli/creating-github-cli-extensions) for tidying your Git workspace!

![gh tidy demo](./gh-tidy-demo.gif)

`gh tidy` does several things:
* Checks out master/main and pulls the latest from remote origin
* Runs 'git gc' to clean up unnecessary files & optimize your local repo
* Checks your local branches for ones that show as merged to master, and asks for your permission to delete them
* Checks your local branches for ones that have their corresponding pull requests merged, and asks for your permission to delete them
* Offers to remove landed worktrees and their branches.
* If flagged, rebases all your local branches to the latest master

## Installation
```sh
gh extension install HaywardMorihara/gh-tidy
```

## Updating
```sh
gh extension upgrade HaywardMorihara/gh-tidy
```

## Usage
Simply run
```sh
gh tidy
```
and it will checkout master/main, pull the latest, and clean up branches for you (with your permission, of course).

If your repo doesn't _have_ a master/main branch, you can specify your trunk branch with the `--trunk <branchname>` parameter

### Worktree cleanup

A worktree has landed when its HEAD is part of trunk or is the head of a merged pull request.
`gh tidy` keeps detached, unlanded, and unverifiable worktrees. It asks before removing a
locked worktree whose directory is missing.

When a landed worktree has uncommitted changes, interactive cleanup lists the changes and
asks whether to discard them and remove the worktree without a backup. Answer `y` to
remove it or `n` to keep the worktree and its changes.

With `--auto-delete-merged`, cleanup saves staged edits, unstaged edits, and untracked files
under `refs/gh-tidy/leftovers/<branch>/<id>` before removing a dirty worktree. If it cannot
save the changes, it keeps the worktree. In both modes, removing a worktree also deletes
ignored files such as `.env` and `node_modules`. Automatic backups exclude ignored files.

Snapshots are kept until you delete them. Use the ref printed during cleanup in these commands.

* `git for-each-ref refs/gh-tidy/leftovers` lists the snapshots.
* `git stash apply --index <ref>` restores the files and their staged state in the current worktree.
* `git update-ref -d <ref>` deletes a snapshot once you no longer need it.

### Non-interactive use

For cron jobs, CI runners, post-merge git hooks, and other non-interactive contexts where the
interactive `(y/n)` prompts would hang, pass `--auto-delete-merged`:

```sh
gh tidy --auto-delete-merged --skip-update-check --skip-gc
```

Or set the environment variable to keep your scripts flag-free:

```sh
export GH_TIDY_AUTO_DELETE_MERGED=true
gh tidy
```

Example post-merge hook (`.git/hooks/post-merge`):

```sh
#!/usr/bin/env bash
GH_TIDY_AUTO_DELETE_MERGED=true gh tidy --skip-update-check --skip-gc
```

In non-interactive mode, `gh tidy` can remove eligible landed worktrees and then delete their
local branches. It protects trunk and branches still checked out in a retained worktree.

## Troubleshooting
If you get an error such as:
```sh
failed to run extension: fork/exec <USER_PATH>/.local/share/gh/extensions/gh-tidy/gh-tidy: permission denied
```
then try:
```sh
gh extension upgrade HaywardMorihara/gh-tidy
```

This was the result of file permissions being ignored by Git. I fixed this in the repo with:
```sh
git config core.fileMode true
```
See [here](https://stackoverflow.com/questions/1580596/how-do-i-make-git-ignore-file-mode-chmod-changes) for more details.
