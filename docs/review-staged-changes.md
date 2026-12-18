# Check your profile before committing

After `git add`, run these commands in the Codespaces terminal.

```bash
git diff --staged --name-only
git diff --staged
```

The first command should list only your profile under `students/`. The second shows the lines you're about to commit. Check that you're comfortable sharing everything marked with a `+`. Press `q` if Git opens a pager.

If you edit your profile again, save it and repeat the workshop's `git add` command. Run both checks again before committing.

[Back to the workshop](../README.md)
