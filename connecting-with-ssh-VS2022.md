1. open Git Bash

    ```
    git clone [Repository_Git_SSH_URL]
    ```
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

3. to connect to GitHub via SSH these [steps](./generate-and-set-private-public-keypair) should be made.