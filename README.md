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
If a landed worktree has uncommitted changes, cleanup depends on how you run `gh tidy`.

* **Interactive** — Review the listed changes. Answer `y` to discard them and remove the worktree without a backup, or `n` to keep it.
* **Automatic** (`--auto-delete-merged`) — Save staged edits, unstaged edits, and untracked files before removal. If the backup fails, keep the worktree.

Removing a worktree deletes ignored files such as `.env`, even in automatic mode.
Automatic backups stay under `refs/gh-tidy/leftovers` until you delete them.
Use the ref printed during cleanup to restore or delete a backup.

```sh
git for-each-ref refs/gh-tidy/leftovers  # List backups
git stash apply --index <ref>            # Restore files and staging
git update-ref -d <ref>                  # Delete the backup
```

Cleanup keeps detached worktrees and those whose HEAD cannot be confirmed as landed.
A locked worktree with a missing directory requires interactive confirmation.
Branch cleanup protects trunk and branches checked out in a retained worktree.

### Non-interactive use

For cron, CI, or a post-merge hook, pass `--auto-delete-merged` or set
`GH_TIDY_AUTO_DELETE_MERGED=true`. Without either, cleanup skips prompts when stdin has no terminal.

```sh
gh tidy --auto-delete-merged --skip-update-check --skip-gc
```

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
