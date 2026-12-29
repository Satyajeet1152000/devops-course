# 7. Git and GitHub (Quick Revision)

In DevOps, Git holds more than app code. It also holds Dockerfiles, pipelines, Terraform files and Kubernetes files. A `git push` is often what starts a deployment.

## Daily commands

| Command | Use |
| --- | --- |
| `git clone <url>` | Copy a repository |
| `git status` | See what changed |
| `git add <file>` | Choose changes for the next commit |
| `git commit -m "message"` | Save them |
| `git pull` | Get changes from GitHub |
| `git push` | Send commits to GitHub |
| `git switch -c <name>` | Create a branch and move to it |
| `git merge <name>` | Bring a branch into the current one |
| `git log --oneline --graph` | Short history |

## Usual team flow

```text
create branch → commit → push → pull request → checks and review → merge → deploy
```

```bash
git switch main
git pull
git switch -c add-health-check
# edit files
git add server.js
git commit -m "Add health check endpoint"
git push -u origin add-health-check
```

Then open a pull request on GitHub. In Unit 5, automatic tests will run on it before the merge.

## Solve a merge conflict

A conflict happens when two branches change the same line. This creates one on purpose:

```bash
mkdir -p ~/git-demo && cd ~/git-demo
git init -b main
echo "PORT=3000" > app.env.example
git add . && git commit -m "Add settings"

git switch -c change-port
echo "PORT=8080" > app.env.example
git commit -am "Use port 8080"

git switch main
echo "PORT=5000" > app.env.example
git commit -am "Use port 5000"

git merge change-port
```

The file now contains both versions:

```text
<<<<<<< HEAD
PORT=5000
=======
PORT=8080
>>>>>>> change-port
```

Keep the correct line, remove the three marker lines, then finish:

```bash
echo "PORT=8080" > app.env.example
git add app.env.example
git commit -m "Merge change-port, use port 8080"
```

To cancel the merge instead, run `git merge --abort` before committing.

## Undo a change

| Situation | Command |
| --- | --- |
| Discard changes in a file that are not staged | `git restore <file>` |
| Remove a file from the next commit | `git restore --staged <file>` |
| Fix the last commit message, before pushing | `git commit --amend` |
| Undo a commit that is already pushed | `git revert <commit>` |

`git revert` adds a new commit that cancels the old one. It is safe on shared branches, and it is a quick way to undo a bad release.

## Mark a release with a tag

```bash
git tag v1.0.0
git push origin v1.0.0
```

A tag names one exact commit, so the version running on a server is always known.

## Keep secrets out of Git

Add this to `.gitignore` before the first commit:

```text
node_modules/
.env
*.pem
*.tfstate
*.tfstate.*
```

Check that a file is ignored:

```bash
git check-ignore -v .env
```

> **⚠️ If a password or key was pushed, change it immediately.** Deleting the file is not enough, because the old commit still contains it.

## Practice

1. Create the conflict above again, and solve it by keeping `PORT=5000`.
2. Make a bad commit, then undo it with `git revert`. Check `git log --oneline`.
3. Create a `.env` file and prove that Git ignores it.

## Summary

- Work on branches, and merge through pull requests.
- Use `git revert` for commits that are already shared.
- Never commit secrets.

**Next:** [Practice Project: Install and Start an App with One Script](08-practice-project.md)
