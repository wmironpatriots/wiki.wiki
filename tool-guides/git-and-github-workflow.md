# Team GitHub Workflow

You'll use **one branch named after your GitHub username** for all onboarding work. No assignment prefixes or extra branches.

## Create your branch

Open the training repository in your terminal. Run this once, replacing `YOUR_USERNAME` with your GitHub username:

```sh
git checkout -b YOUR_USERNAME
git push -u origin YOUR_USERNAME
```

If you've already created the branch, switch to it:

```sh
git checkout YOUR_USERNAME
```

## Working on an assignment

Check your branch and files before starting:

```sh
git branch
git status
```

Commit related changes together. Use a short message that says what you changed:

```sh
git add .
git commit -m "Add Fibonacci program" -s
git push
```

The `-s` adds the sign-off required by our contributor guidelines.

## Getting a review

Open **one onboarding PR** from your username branch to the base branch named by the software lead. Title it `YOUR_USERNAME: onboarding`.

Keep that PR open and keep using the same branch through onboarding. When an assignment is ready, comment on the PR with its name, how to run it, and the requested results. For example: "A.2 ready for review."

Fix review comments on the same branch and push again. The PR updates automatically. Don't delete your branch or open a new PR for the next assignment.

## If something goes wrong

Read the error before trying more commands. If Git reports a conflict, stop and ask an experienced member to help you resolve it. Don't force-push or discard work to make the error disappear.

---

[Git & GitHub Basics](basic-git-github) | [Home Page](Home)
