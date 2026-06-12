# wks

Remove a git worktree by branch name and cd back to main.

## Usage

```sh
wks <branch>
```

## What it does

1. Finds the worktree directory for the given branch
2. Deletes it
3. Prunes the worktree reference
4. cds you back to main

## Setup

Add to your `.zshrc`:

```sh
wks() { eval "$(/Users/shubhamnaik/Developer/wks/wks "$@")"; }
```
