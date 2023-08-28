# 1. Creation of SSH-keypair

    ### to check whether an existing SSH-key pair exists:

    ```
    ls -la ~/.ssh

    ```

    ### to create a new SSH-key pair

    ```
    ssh-keygen -t ed25519 -C [s.farzan@meyer-logistik.com](mailto:s.farzan@meyer-logistik.com)
    ```

    Explanation: -t = for type, C = for Comment
    > **_NOTE:_**  there are other key pair creation algorithms such as RSA, SHA, etc., but ed25519 is more secure.

    ### to rename the default key a name 

    ```
    mv <old_name> <new_name> 
    ```

    ### to make the SSH-key pair more secure
    Enter passphrase (empty for no passphrase):

    ### to repeat the passphrase 
    Enter same passphrase again:

    ### now the fingerprint is created

    ### to check the newly created SSH-key pair

    ```
    ls -la ~/.ssh
    ```

    ### to start the SSH-agent in the background

    ```
    eval "$(ssh-agent -s)"
    ```
    output: Agent pid 1460 (for example)

    ### to add the newly created SSH-key to the SSH-agent

    ```
    ssh-add ~/.ssh/id_ed25519
    ```
    Identity added: /c/Users/sfarzan/.ssh/id_ed25519_claudgithub ([s.farzan@ymeyer-logistik.com](mailto:s.farzan@ymeyer-logistik.com))

    ### to test the SSH-Key

    ```
    ssh -T git@github.com
    ```

    Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
    Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.
    Hi sinafarzan! You've successfully authenticated, but GitHub does not provide shell access.

# 2. Set public key in GitHub

    ### to copy the SSH public key to your clipboard

    ```
    clip < ~/.ssh/id_ed25519_claudgithub.pub 
    ```
    or
    ```
    cat ~/.ssh/ id_ed25519_claudgithub.pub | clip
    ```

    ### click on Profile/Settings/SSH and GPG keys

    ### click on "New SSH key" and enter the public key already copied to clipboard

    ### click on "New GPS key" and enter the public key already copied to clipboard