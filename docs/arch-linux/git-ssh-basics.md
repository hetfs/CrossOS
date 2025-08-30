---
id: git-ssh-basics
title: Git SSH Basics
sidebar_position: 4
description: Learn how to configure Git and SSH on Arch Linux for secure GitHub integration.
---

# 🔑 Git SSH Setup on Arch Linux

This guide covers installing Git, generating SSH keys, managing multiple accounts, and securing your setup for GitHub integration.

---

## **1. Installation & Basic Setup**

### Install Git & OpenSSH
```bash
sudo pacman -S git openssh
````

### Configure Global Identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global core.editor "nvim"  # Replace with vim, code, etc.
git config --global init.defaultBranch main
```

### Verify Config

```bash
git config --list
```

---

## **2. SSH Key Management**

### Generate a Secure Key (Ed25519 recommended)

```bash
ssh-keygen -t ed25519 -a 100 -C "personal@email.com" -f ~/.ssh/personal
```

🔎 **Options explained**

* `-t ed25519` → modern, secure algorithm
* `-a 100` → strengthens passphrase hashing
* `-C` → comment/label for key
* `-f` → filename (useful for multiple accounts)

👉 Result:

* `~/.ssh/personal` → private key (**keep secret**)
* `~/.ssh/personal.pub` → public key (**upload to GitHub**)

### Legacy RSA (if needed)

```bash
ssh-keygen -t rsa -b 4096 -C "email@example.com"
```

### Copy Public Key

```bash
# X11
xclip -selection clipboard < ~/.ssh/personal.pub
# Wayland
wl-copy < ~/.ssh/personal.pub
# Fallback
cat ~/.ssh/personal.pub
```

### Add Key to SSH Agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/personal
ssh-add -l   # verify
```

---

## **3. GitHub Integration**

### Add Key to GitHub

1. Go to [GitHub SSH Keys Settings](https://github.com/settings/keys)
2. Click **New SSH Key**
3. Paste contents of `~/.ssh/personal.pub`
4. Save with a descriptive title (e.g., *Arch Laptop*)

### Test Connection

```bash
ssh -T git@github.com
```

Expected:

```
Hi username! You've successfully authenticated...
```

---

## **4. Repository Operations**

### Clone a Repo

```bash
git clone git@github.com:username/repo.git
```

### Initialize a New Repo

```bash
mkdir project && cd project
git init
git remote add origin git@github.com:username/repo.git
```

---

## **5. Multiple Accounts with `~/.ssh/config`**

When using personal + work accounts, configure separate keys:

```bash
# ~/.ssh/config

# Personal account
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/personal
  IdentitiesOnly yes

# Work account (alias)
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/work
  IdentitiesOnly yes
```

🔄 Usage:

* Personal → `git clone git@github.com:user/repo.git`
* Work → `git clone git@github-work:company/repo.git`

---

## **6. Advanced Config Options**

### Conditional Git Config

```ini
# ~/.gitconfig
[includeIf "gitdir:~/work/"]
  path = ~/.gitconfig-work
[includeIf "gitdir:~/personal/"]
  path = ~/.gitconfig-personal
```

Example `~/.gitconfig-work`:

```ini
[user]
  name = Work Name
  email = work@company.com
```

### Repo-Specific Identity

```bash
git config user.name "Project Specific"
git config user.email "project@email.com"
```

---

## **7. Security Best Practices**

* Use **strong passphrases** for all SSH keys
* Set strict permissions:

  ```bash
  chmod 700 ~/.ssh
  chmod 600 ~/.ssh/*
  chmod 644 ~/.ssh/*.pub
  ```
* Rotate keys annually
* Enable **2FA** on GitHub
* Use **hardware tokens** (YubiKey) for critical accounts
* Audit authorized keys:

  ```bash
  cat ~/.ssh/authorized_keys
  ```

---

## **8. Troubleshooting**

### Permission denied (publickey)

```bash
ssh-add -l        # check loaded keys
ssh-add ~/.ssh/personal
```

### Wrong key used

```bash
ssh -vT git@github.com   # debug which key is tried
```

### Switch account remotes

```bash
git remote set-url origin git@github-work:company/repo.git
git remote -v
```

### Debug permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```

---

## **9. Productivity Enhancements**

### Git Aliases

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
```

### Credential Caching

```bash
git config --global credential.helper 'cache --timeout=3600'
```

---

## **10. Quick Reference Cheat Sheet**

| Task              | Command                                  |
| ----------------- | ---------------------------------------- |
| Generate Key      | `ssh-keygen -t ed25519 -C "email"`       |
| Add Key to GitHub | `cat ~/.ssh/id_ed25519.pub`              |
| Test Connection   | `ssh -T git@github.com`                  |
| Clone Repo        | `git clone git@github.com:user/repo.git` |
| Switch Accounts   | `git config user.email "new@email.com"`  |
| Debug Issues      | `ssh -vvT git@github.com`                |

---

🚀 **Pro Tip**: For maximum security, consider using `gpg-agent` or hardware tokens for SSH authentication.

