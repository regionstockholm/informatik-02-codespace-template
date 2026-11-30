# Updating your repository copy from the template repository

[← Back to README](README.md)

A repository you create with **Use this template** is a separate Git repository. GitHub does _not_ auto-sync it when the template (e.g. `informatik-02-codespace-template`) changes (unlike a fork’s **Sync fork** button). GitHub also does **not** copy the template’s commit history into your repo — only the files at one snapshot — so your `main` and the template’s `main` are unrelated histories until you link them once (see below).

**One-time setup** — in your copy’s clone, add the template as an extra remote (name it `upstream`; keep `origin` as your repo):

```bash
git remote add upstream https://github.com/regionstockholm/informatik-02-codespace-template.git
```

**If/when you want updates from the template** — run these in a terminal in your clone (or Codespace):

```bash
git fetch upstream
git checkout main
git merge upstream/main
git status
```

**First merge only:** if Git says `fatal: refusing to merge unrelated histories`, that is expected for a repo created from the template. Run the same merge once with:

```bash
git merge upstream/main --allow-unrelated-histories
```

Resolve conflicts (very common in `README.md` if you rewrote it; also possible under `.devcontainer/`):

- Either manually: remove `<<<<<<<` / `=======` / `>>>>>>>` markers, `git add` the fixed files, then `git commit` (or `git merge --continue`).
- Or ask the AI in VS Code Chat to help resolve the conflicted files.

After this one-time merge, later updates can use plain `git merge upstream/main` without the extra flag.

**Partial updates (optional):** if you only want maintainer changes in certain paths (e.g. tooling, not the template README), after `git fetch upstream` you can bring over paths explicitly, then review and commit — for example:

```bash
git checkout upstream/main -- .devcontainer/ .github/
```

That overwrites those folders in your working tree with the template versions; adjust the paths to what you need.

**After a successful merge:** `git push origin main`. If `.devcontainer/` changed, rebuild the dev container (**Command Palette** → **Codespaces: Rebuild Container**).

Later runs: if `git merge upstream/main` prints **`Already up to date.`**, your branch already contains the template commits you merged previously. Use `git log --oneline main..upstream/main` to see template commits you have not merged yet.

You only need the steps above; there is no requirement to merge on every template change. Cherry-pick individual commits if you only want part of an update.

## Suggesting a change to the template

A repository created with **Use this template** is not a fork, but you can still suggest improvements to the template maintainers. You do not need to merge the template history into your repository or have write access to the template repository.

1. Make the proposed change in your own clone. Keep it focused on the files and changes that should go into the template. Review the diff, and make sure it does not include personal settings, secrets, or unrelated project changes.
2. If the change is not committed yet, create a patch file from your tracked changes:

   ```bash
   git diff --binary > template-suggestion.patch
   ```

   To include only selected paths, add them after `--`, for example `git diff --binary -- .devcontainer/ .github/ > template-suggestion.patch`. Untracked new files are not included by `git diff`; mention them in the issue or add them to the patch separately.
3. Open an issue in [the template repository](https://github.com/regionstockholm/informatik-02-codespace-template/issues) explaining the problem and why the change would help. If issues are enabled, attach `template-suggestion.patch` to the issue (for example, drag the file into the issue description) or paste the diff in a fenced code block. Include the relevant file paths and any context the maintainers need to review it.

You can create the patch yourself or ask an AI assistant to draft one from your description. For example, ask it to propose a focused change to specific template files and produce a unified diff/patch. Review the proposed changes carefully, test them where practical, and create or verify the patch in your clone before submitting it. Do not share secrets or private information with an AI tool.

An issue with a patch is a proposal for the maintainers to review and apply; it does not automatically change the template or create a pull request. If you want to submit a change for direct review and merging, fork the template repository, commit the change in your fork, and open a pull request to the template.
