# Preface to Onboarding
Welcome to onboarding, the process of getting you up to speed with our team's coding standards, practices, and workflows!

Before you get started on anything, ensure that you complete **these prerequisites**:
* Install all tools using the [Install Tooling](install-tooling) Guide

---
## Setting up the workspace
To get started, you will need to fork this repository and then clone it to your computer

### 1. Fork this repository
Go to https://github.com/wmironpatriots/wiki/fork
* Make sure "Copy `main` branch only" is selected
* Press "Create Fork"

### 2. Clone your fork 
Open your terminal and run the following commands
```Bash
mkdir documents # create a folder called "documents"

cd documents # change working directory to the "documents" folder

git clone https://github.com/<YOUR-USERNAME-GOES-HERE>/wiki.git # clone your fork

cd wiki # go inside the cloned repository

git checkout -b <YOUR-USERNAME-GOES_HERE> # create a new branch under your username

git remote add upstream https://github.com/wmironpatriots/wiki.git # create new remote named upstream linking to real repo
```

Make sure to replace the username placeholders with your username in lowercase

Don't worry too much about what these commands mean and do, we'll go over that later

### 3. Open the new `wiki` folder in your documents inside of VScode

You're now ready to start development!

---

## The 3 big tips

While going through these pages, keep these three practices in mind as they will help you learn better:

1. If you don’t understand a concept:
    * Try and ask an expirenced member of the team
    * Try and ask another software member
    * Search it up yourself; Use google or an LLM

2. Do the practice problems and exercise on your own. You want to have an actual understanding of what you learn, searching up answers or getting them from other people should only come out of desperation.

3. If you can’t find someone to help you, you can look it up or try using an LLM (chat gpt or gemini). Keep in mind that LLMs can unreliable.

---

[Next Page: Onboarding A](onboarding-a) | [Home Page](Home)