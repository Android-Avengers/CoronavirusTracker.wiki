## Git

### Local Repo Git Setup

To setup Git for specific project

1. Open ```.git/config``` from project root
2. Add following lines to the top of the config file:

    ```
    [user]
        name = <name>
        email = <email>
    ```

Git should now prioritize local configurations over global

## SSH

### Standard Setup
1. Navigate to ```~/.ssh/```
2. Generate SSH keys
    ```
    ssh-keygen -t rsa -b 4096 -C "<ID>+<username>@users.noreply.github.com"
    ```
3. Copy public key and add it to GitHub Account

### Multi Setup

1. Open ```~/.ssh/config```
2. Update file:
    ```
    # Personal GitHub Account
    Host github.com
    HostName github.com
    User git
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/id_rsa

    # Second GitHub Account
    Host github.com-<predicate>
    HostName github.com
    User git
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/<other_rsa>
    ```

2. Clone Repo
    ```git clone git@github.com-<predicate>:<group>/<project>.git```

   [Detailed Article Explanation](https://medium.com/@xiaolishen/use-multiple-ssh-keys-for-different-github-accounts-on-the-same-computer-7d7103ca8693)

   [Mac Setup](https://gist.github.com/jexchan/2351996)
