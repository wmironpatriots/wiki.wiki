# Install Tooling

This is a quick guide for installing all essential tools for FRC software development!

---
## IDE setup
An Integrated Development Environment (IDE), is an app bundled with a bunch of tools to make development easier for you. There are a few IDEs that you can use:

### WPIlib vscode
Follow the instructions here: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html

* Select "Install for this User"
* Install "Everything"
* Choose "Download for this computer only"

### Intellj
Since we utilize gradlew for building our code, you can just generate an idea project file using built in tasks. When you first open any codebase we use:
* Run `./gradlew idea` in a CLI
* Open the file generated `codebaseName.ipr` in Intellj
* When prompted, make sure you select **Gradle Build**

## Git and GitHub

### GitHub setup
Create an account at https://github.com/signup

Then DM the organization owner so you can be invited

### `git` cli setup
You may download a git installable at https://git-scm.com/install/

This guide may help if you're having trouble https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

### `gh` cli setup
GitHub has an offical cli tool that can help you easily auth your credentials

#### 1. Install the cli
###### Ubuntu or WSL users
```
sudo snap install gh
```

###### MacOS and Windows
Download an installable from here https://cli.github.com/

###### Any other OS
Man you're probably using some random linux distro go figure it out yourself nerd

##### you can confirm that things work by running `gh --version`

#### 2. Authenticate
Run this command to initiate the sign-in process
```
gh auth login
```

* When asked to choose a GitHub host, choose GitHub.com
* For protocol, choose SSH
* Don't use a passphrase
* Authenticate using "Login with a web browser"
* Continue following the instructions. It will generate and register your SSH key with GitHub automatically.

##### you can confirm everything worked by running `gh auth status`

#### 4. Test SSH connection
```
ssh -T git@github.com
```
if you see some successful message with your GitHub username, you're good to go!

## Other tools
Here are some other things that you might not need now, but may become useful later down the line

* [Advantage Scope (comes with WPIlib vscode)](https://docs.advantagescope.org/overview/installation)
* [FRC game tools (includes DriverStation)](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html#installing-the-frc-game-tools)

---
Nice job :)

[Home Page](Home.md)