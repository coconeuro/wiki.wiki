Instructions:
https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent


**tl;dr**

1. Create an SSH key

`ssh-keygen -t ed25519 -C "your_email@example.com"`

2. Add your SSH private key to the ssh-agent

`ssh-add ~/.ssh/id_ed25519`

3. Select and copy the contents of the id_ed25519.pub file

`cat ~/.ssh/id_ed25519.pub`

4. In GitHub, go to Settings -> Access -> SSH and GPG keys -> Add SSH key

5. Git config file

The .git/config file should have these entries (example shown for the ccc repository):

```
[remote "origin"]
        url = git@github.com:coconeuro/ccc.git
        fetch = +refs/heads/*:refs/remotes/origin/*
[user]
        name = your_github_username
        email = your_email@example.com
```


**Solution for multiple Github Accounts, each with an SSH key**

1. Create an SSH key

`ssh-keygen -t ed25519 -C "your_email@example.com"`

(Enter a filename of the form ~/.ssh/id_ed25519.github-profilename, where profilename is an identifying name you give to this SSH key)

2. Add your SSH private key to the ssh-agent

`ssh-add ~/.ssh/id_ed25519.github-profilename`

3. The .git/config file should have these entries (example shown for the ccc repository):

```
[remote "origin"]
        url = git@github.com-profilename:coconeuro/ccc.git
        fetch = +refs/heads/*:refs/remotes/origin/*
```

4. In your ~/.ssh/config, for each profile, enter an entry of the form:

```
# GitHub: profilename
Host github.com-profilename
        HostName github.com
        User git
        IdentityFile ~/.ssh/id_ed25519.github-profilename
        IdentitiesOnly yes
```