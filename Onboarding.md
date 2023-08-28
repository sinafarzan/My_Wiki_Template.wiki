# New Developer Onboarding

Welcome to [Project]! We're excited to have you and hope you'll find these resources helpful.

Onboarding resources:

| Doc | Overview |
|--|--|
| [Engineering Team Introduction](./Onboarding#engineering-team-introduction)| A brief introduction |
| [Tools](./Onboarding#project-tools) | Tools you will need to install on your machine |
| [Development Machine Setup](./Onboarding#development-environment) | Development machine setup for this project |
| [Accounts](./Onboarding#accounts) | Accounts you will need access to |


# Engineering Team Introduction

## Work Hours

Team work from [X] to [Y] in [Timezone].

## Communication

Team using ***MS-Teams*** for communication. We are available on ***Daily Scrum Meeting***.

## Important Meetings

Below is the table of important events with their timing.

| Event       | Time                     | Required       |
| ------------- | ------------------------ | -------------- |
| [Daily Scrum] | [02:45 pm to 03:00 pm CET] | [Yes] |
| [...] | ... to ... CET| [Optional |

<br>

# Project Tools

Please install following tools:


| Tool               | Version   | Required       |
| ------------------ | --------- | -------------- |
| Visual Studio 2022 with Git Add-on | 17.7.2 | Yes |
| MS SQL Server Management Studio | 19.0.2 | Optional |
| Git Bash | 2.40.1 | Optional |

<br>

# Development Environment

All developers should have tools mentioned here installed on their machine.

## 1. Git configuration with Visual Studio 2022
* create a local and remote git repository in one step

![](https://github.com/sinafarzan/My_Wiki_Template/blob/master/images/git_menu.png)

![](https://github.com/sinafarzan/My_Wiki_Template/blob/master/images/create_git_repository.png)

### Connecting to Github using [HTTPS](./connecting-with-https-VS2022)

### Connecting to Github using [SSH](./connecting-with-ssh-VS2022)

1. open Git Bash
    * go to project folder and write the following git commands:
      ```
      git init
      git add .
      git commit -m 'Add new project'
      git remote add origin git@github.com:sinafarzan/ConsoleApp3.git
      ```

    * to check the remote settings:
        * git remote -v
        * output (SSH-Connections):
            * origin git@github.com:sinafarzan/ConsoleApp3.git (fetch)
            * origin git@github.com:sinafarzan/ConsoleApp3.git (push)                                    

2. open VS2022 and check these SSH-Remote-Connections under Git/Settings/Source Control/Git Repository Settings/Remotes

## 2. Git command-line configuration

Make sure you have configured your user with Git. This information will be used by Git.

```
git config --global user.name "Your Fullname"
git config --global user.email "Your company Email"
```
Windows users should use [Git bash](https://git-scm.com/download/win) for better command-line experience.

If you are not well-versed with Git then you can read the [tutorial](https://github.com/shekhargulati/git-the-missing-tutorial).

## Connecting to Github using [HTTPS](./connecting-with-https)

## Connecting to Github using [SSH](./connecting-with-ssh)

Refer to this [link](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh) to setup SSH for your Github account.

## Clone the application

Clone the application using the following command.

```
git clone [Repository_Git_SSH_URL]
```

## Building the application

To build the application please run following command.

```
[BUILD CMD]
```

# Accounts
For a new team member we need access to following services.

Service	Details	Required
[Service 1]	[Follow these steps to get a new account]	[Yes/No]
