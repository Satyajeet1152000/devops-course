# 1. What DevOps Is and Its Lifecycle

DevOps is a way of working where the people who **write** software and the people who **run** it work as one team, and repeated work is automated.

The goal is simple: release small changes often, safely, and fix problems quickly.

## The problem it solves

Consider an online shop that needs a new "Apply coupon" button.

| Step | Without DevOps | With DevOps |
| --- | --- | --- |
| Code is finished | Waits weeks for the next big release | Merged the same day |
| Testing | Done by hand, sometimes skipped | Runs automatically on every change |
| Deployment | Someone copies files to the server | A pipeline does it the same way every time |
| Something breaks | Customers report it | An alert reports it |
| Going back | Nobody is sure what changed | Return to the previous version |

A common old problem is *"it works on my machine"*: the laptop and the server have different versions or settings. Much of DevOps is about removing that difference.

## From SDLC to Agile to DevOps

Every piece of software goes through the same kinds of work. Together they are called the **SDLC** (software development life cycle):

| Phase | Question | Coupon button |
| --- | --- | --- |
| **Requirements** | What is needed? | One coupon per order, 10% off |
| **Design** | How will it work? | A new field, a table for coupons |
| **Development** | Write the code | Field, check and calculation |
| **Testing** | Does it work? | Expired coupon, wrong code, two coupons |
| **Deployment** | Bring it to the users | New version on the server |
| **Maintenance** | Keep it working | Fix errors, add new coupon types |

The SDLC says **what** has to be done. Waterfall and Agile are two ways to **organise** it.

```text
Waterfall:  Requirements ─► Design ─► Development ─► Testing ─► Release
            └──────────────── one big round, many months ──────────────┘

Agile:      [small round] ─► [small round] ─► [small round] ─► ...
             1 to 4 weeks     1 to 4 weeks     1 to 4 weeks
```

| | Waterfall | Agile | Agile with DevOps |
| --- | --- | --- | --- |
| **Main idea** | Finish one phase, then start the next | Work in small rounds and use the feedback | Also automate the way to the users |
| **Coupon button** | Arrives with 40 other features after eight months | Finished after two weeks, but may wait for a release | Live soon after it is finished |
| **A wrong idea is noticed** | At the end | After a few weeks | After days, from real use |
| **Fits** | Fixed requirements, such as strict legal rules | Requirements that change | Software that is updated often |

> **Agile or DevOps?** They do not compete. Agile improves how a team plans and builds software. DevOps extends this to testing, releasing and running it. Many teams use both.

### Scrum and Kanban

These are two common ways to work in an Agile team:

- **Scrum** works in rounds of fixed length, called sprints. Each sprint has a goal.
- **Kanban** has no rounds. Tasks move across a board, and only a few may be in progress at the same time.

| Word | Meaning |
| --- | --- |
| **Backlog** | Ordered list of everything that could be done |
| **User story** | A task from the view of a user: *"As a customer, I want to enter a coupon, so that I pay less"* |
| **Sprint** | A round of fixed length, at most one month, often two weeks |
| **Daily stand-up** (Daily Scrum) | Short daily meeting, at most 15 minutes: progress, plan, problems |
| **Review** | Show the result and collect feedback |
| **Retrospective** | The team discusses how to work better in the next sprint |
| **WIP limit** | Highest number of tasks in progress at the same time (*work in progress*) |

### Try it: a small Kanban board

GitHub Projects is enough for this. Jira works in a similar way.

1. On GitHub, open the profile picture → **Projects** → **New project**, choose **Board**, and name it `Coupon button`.
2. Add these tasks to the first column:

```text
Add a coupon field at checkout
Refuse expired coupons
Test: wrong code shows a message
Deploy the new version
Watch the errors after the release
```

3. Open the menu of the column **In Progress**, and set its limit to `2`.
4. Move two tasks to **In Progress**. Before a third one starts, one of them has to reach **Done**.

GitHub shows when the limit is exceeded, but does not block the move. The limit is an agreement in the team: **finish work before starting more**.

The last two tasks belong on the board too. In DevOps, a feature is not done when the code is written, but when it runs well for its users.

## The DevOps lifecycle

The DevOps lifecycle contains the same work as the SDLC, but as a loop that never ends:

```text
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
  ↑                                                          │
  └──────────────────── feedback ────────────────────────────┘
```

What is learned in monitoring decides what gets planned next.

Here is the coupon button going through the loop:

| Stage | What happens | Example tools |
| --- | --- | --- |
| **Plan** | Write the task: "Add coupon field at checkout" | GitHub Issues, Jira |
| **Code** | Write the change on a branch | Git, GitHub |
| **Build** | Package the app into something that can run | Docker |
| **Test** | Check that checkout still works | GitHub Actions |
| **Release** | Give the tested package a version, such as `v1.4.0` | Git tags, image registry |
| **Deploy** | Put that version on the server | AWS, Terraform, Kubernetes |
| **Operate** | Keep it running, and add capacity when needed | Linux, Kubernetes |
| **Monitor** | Watch errors, speed and server health | Prometheus, Grafana |

## CI and CD

These two terms appear everywhere in DevOps.

- **CI (Continuous Integration):** every change is merged often, then built and tested automatically.
- **CD (Continuous Delivery or Deployment):** every change that passes is ready to release, or is released automatically.

```text
git push → build → test → deploy
           └──── CI ───┘   └ CD ┘
```

## See the problem in practice

The commands below act like a manual deployment. Two folders play the roles of the laptop and the server.

```bash
mkdir -p ~/deploy-demo/laptop ~/deploy-demo/server
cd ~/deploy-demo

echo "version 1" > laptop/app.txt
echo "color=blue" > laptop/config.txt
cp laptop/app.txt laptop/config.txt server/
```

Now change both files, but deploy by hand and forget one:

```bash
echo "version 2" > laptop/app.txt
echo "color=green" > laptop/config.txt
cp laptop/app.txt server/

diff -r laptop server
```

Output:

```text
diff -r laptop/config.txt server/config.txt
1c1
< color=green
---
> color=blue
```

The server now runs the new app with the old settings. No command failed and no error appeared.

The fix is to put the steps in a script, so that no step can be forgotten:

```bash
cat > deploy.sh <<'EOF'
#!/usr/bin/env bash
set -e

cp laptop/* server/
diff -r laptop server
echo "Deployed: $(cat server/app.txt)"
EOF

bash deploy.sh
```

Output:

```text
Deployed: version 2
```

This is the main idea of DevOps in a few lines: **automate the step, then check the result**.

## Common misunderstandings

| Statement | Reality |
| --- | --- |
| "DevOps is a tool" | It is a way of working. Tools only support it |
| "DevOps means no testing team" | Testing still matters; more of it is automated |
| "Installing Kubernetes means doing DevOps" | A small app with a good pipeline can be better DevOps than a complex setup |

## Practice

1. Change `laptop/app.txt` to `version 3`, run `deploy.sh`, and check `server/app.txt`.
2. Add a new file in `laptop/` and deploy again. Does it reach the server?
3. Delete a file from `laptop/` and deploy again. What does `diff` report, and why?
4. Pick any app used daily. Write one example activity for each of the eight lifecycle stages.
5. Waterfall, Scrum or Kanban: a support team gets new requests every hour; a team builds a new app and shows progress every two weeks; a machine must meet requirements that are fixed by law?
6. A team works in two-week sprints, but releases only twice a year. Is it Agile? Is it DevOps?

<details>
<summary>Answer for 3</summary>

`cp` only adds and overwrites files. It never deletes, so the old file stays on the server. `diff` prints `Only in server: ...` and the script stops, because `set -e` ends the script when a command fails.

</details>

<details>
<summary>Answers for 5 and 6</summary>

5. Kanban, because the work cannot be planned in rounds. Scrum, because of the regular feedback. Waterfall can fit, because the requirements hardly change.
6. It plans and builds in an Agile way, but real users give feedback only twice a year. The DevOps part is missing: small, automated and frequent releases.

</details>

## Summary

- The SDLC describes the work, Agile organises it in small rounds, and DevOps automates the way to the users.
- DevOps joins building and running software into one continuous loop.
- Manual steps get forgotten; scripts and pipelines repeat them exactly.
- CI builds and tests every change. CD gets the tested change to users.

**Next:** [Files, Folders and Permissions](02-files-folders-and-permissions.md)
