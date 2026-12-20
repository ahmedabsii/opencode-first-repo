# Cheatsheet

## Git

```bash
git status -sb                 # short status with branch
git log --oneline --graph -20  # recent history as a graph
git diff --staged              # what's about to be committed
git commit --amend --no-edit   # add staged changes to the last commit
```

## GitHub CLI

```bash
gh auth status                 # who am I, and what can I do
gh repo create NAME --public --source=. --push
gh repo view --web             # open the repo in a browser
gh pr create --fill            # PR from the current branch
```

## Markdown

| Syntax | Result |
| --- | --- |
| `**bold**` | **bold** |
| `_italic_` | _italic_ |
| `` `code` `` | `code` |
| `- [ ] task` | a checkbox |
