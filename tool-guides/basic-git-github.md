In this guide, we will go over what Git and GitHub are and why we use them.

## Prerequisites
**We highly recommend reading these pages before this one:**
* [Install Tooling](install-tooling)
* [Filesystems and common CLI tools](filesystems-and-cli)

# What is Git?
As we develop our code, changes we make can quickly lead to bugs and issues. When it's not apparent what someone did, we can lose copious amounts of time debugging. To prevent this, we need the ability to take **snapshots** of our code every time related changes are made. In this way, when something breaks or isn't working, we can easily go back to the previously working snapshot. This is called **version control**.


**Git is a version control system**. It allows us to take snapshots of changes and then upload them to GitHub, so other people on our team can access and work on our code as well. We call these snapshots **commits**, and Git stores a history of commits for our code. This means that when anything breaks, and we struggle to fix it, we can either see what was changed between the last working commit and the most recent one, or we can just revert to the last working commit. 

In addition, Git allows us to work in **branches**. These are different parallel version of our code, and they allow us to work on different things at once. One member could work on subsystem code while another works on autonomous routines.

# Resources
We recommend reading one of these pages:
* [WPIlib's Git Guide](https://docs.wpilib.org/en/stable/docs/software/basic-programming/git-getting-started.html)
* [GitHub Git Guide](https://docs.github.com/en/get-started/using-git/about-git?search-overlay-open=true)
* [Video Guide](https://www.youtube.com/watch?v=r8jQ9hVA2qs&t=43s)

# Example commands
Here are some example commands that you can run. Keep in mind that this isn't a supplement for the Git Guides listed above

### `add`, `commit`, and `push`
```Bash
git add . # Puts all of your changes on the stage
git commit -m "commit message" -s # Creates a new commit of all staged changes, -s signs it off to complete contributor guidelines
git push # Uploads your new commits to GitHub for others :)
```

### `branch` and `checkout`
Running `git branch` will show what branch you're on

Running `git branch -r` will show all available branches on GitHub 

Running `git checkout branch-name` will open the branch called `branch-name`

Running `git checkout -b branch-name` creates a new branch called `branch-name`. This branch only exists on your computer, however you can push it to GitHub by running `git push --set-upstream origin branch-name`

### `status`
Running `git status` shows you what changes are staged and which ones are unstaged

### `pull` and `push`
Running `git pull` downloads all new commits on the branch you're working on. **Run this before doing anything new**

As said before, `git push` uploads your new commits to the GitHub branch

### Quick note about conflicts
If Git ever says you have conflicts when pulling code, and you don't care about recent changes you've made, just run `git pull --force`

However, if Git says you have conflicts when pushing code, ***NEVER EVER FORCE PUSH***. Contact an experienced member immediately. 

# Final Tips and Tricks
* Try to ensure that your code at least compiles before committing
* Follow https://udacity.github.io/git-styleguide/index.html when writing your commit messages
* Before writing anything, remember to always
    * Check what branch you're on 
    * Run status to check if there are unstaged files
    * Pull from GitHub

--- 

[Home Page](Home)