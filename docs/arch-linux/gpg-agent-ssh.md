---
id: gpg-agent-ssh
title: 🔐 GPG-Agent SSH Authentication
sidebar_position: 5
description: gpg-agent for stronger security, hardware token support, and advanced SSH key management.
---

# 🔐 GPG-Agent for SSH Authentication

For users who need **maximum security**, replacing `ssh-agent` with `gpg-agent` provides several advantages:

- ✅ **Hardware token support** (YubiKey, Nitrokey, etc.)
- ✅ **Configurable passphrase caching** with flexible timeouts
- ✅ **Smartcard integration**
- ✅ **More secure SSH forwarding** with stricter controls

---

## ⚡ Quick Start (Essential Commands)

<details>
<summary>Click to expand</summary>

```bash
# 1. Install dependencies
sudo pacman -S gnupg pinentry scdaemon pcsc-tools

# 2. Enable SSH support in gpg-agent
echo "enable-ssh-support" >> ~/.gnupg/gpg-agent.conf

# 3. Configure environment in your shell
echo 'export GPG_TTY=$(tty)' >> ~/.zshrc
echo 'gpg-connect-agent updatestartuptty /bye >/dev/null' >> ~/.zshrc

# 4. Generate a key (software or hardware)
gpg --full-generate-key    # OR: gpg --card-edit

# 5. Export as SSH key
gpg --export-ssh-key KEY_ID > ~/.ssh/id_gpg.pub

# 6. Point SSH to gpg-agent
echo "IdentityAgent ~/.gnupg/S.gpg-agent.ssh" >> ~/.ssh/config
gpgconf --kill gpg-agent && gpgconf --launch gpg-agent

# 7. Add to GitHub/GitLab
cat ~/.ssh/id_gpg.pub
````

✅ Done — now test with:

```bash
ssh -T git@github.com
```

</details>

---

## 1. Prerequisites

### Install required packages

```bash
sudo pacman -S gnupg pinentry scdaemon pcsc-tools
```

### Verify GPG version (2.1+ required)

```bash
gpg --version | head -n1
```

---

## 2. Configure GPG-Agent for SSH

### Edit `~/.gnupg/gpg-agent.conf`

```bash
cat > ~/.gnupg/gpg-agent.conf << EOF
# Enable SSH support
enable-ssh-support

# Pinentry program
pinentry-program /usr/bin/pinentry-tty

# Cache settings (in seconds)
default-cache-ttl 86400
max-cache-ttl 172800

# Optional GUI pinentry
# pinentry-program /usr/bin/pinentry-gtk-2
EOF
```

### Update shell configuration (`~/.bashrc` or `~/.zshrc`)

```bash
export GPG_TTY=$(tty)
gpg-connect-agent updatestartuptty /bye >/dev/null
```

---

## 3. Generate an Authentication Key

### Option A: Software key

```bash
gpg --full-generate-key
```

1. Choose `(8) RSA (set your own capabilities)`
2. Enable **Authenticate** capability (`S` to toggle)
3. Select **4096-bit** key size
4. Set an expiration (recommended: 1–2 years)

### Option B: Hardware key (recommended)

```bash
gpg --card-edit
```

1. Insert your YubiKey/Nitrokey
2. Run:

   ```
   admin
   generate
   ```

---

## 4. Export SSH Public Key

### List authentication keys

```bash
gpg -K --with-keygrip
```

### Export as SSH key

```bash
gpg --export-ssh-key KEY_ID > ~/.ssh/id_gpg.pub
```

(Replace `KEY_ID` with your authentication key ID)

---

## 5. Configure SSH to Use GPG-Agent

### Update SSH config

```bash
echo "IdentityAgent ~/.gnupg/S.gpg-agent.ssh" >> ~/.ssh/config
```

### Restart agent

```bash
gpgconf --kill gpg-agent
gpgconf --launch gpg-agent
```

---

## 6. Add Key to GitHub/GitLab

```bash
cat ~/.ssh/id_gpg.pub
```

1. Copy the output
2. Add it to **SSH Keys** in GitHub/GitLab settings

---

## 7. Verification

### Test SSH authentication

```bash
ssh -T git@github.com
```

### Check active keys

```bash
gpg-connect-agent 'keyinfo --list' /bye
```

---

## 8. Advanced Security Features

* **Automatic key expiration**

  ```bash
  gpg --quick-add-key KEY_ID rsa4096 auth 1y
  ```

* **Offline master key**

  ```bash
  gpg --export-secret-keys --armor KEY_ID > master.key
  gpg --delete-secret-key KEY_ID
  ```

* **Smartcard-only mode**

  ```bash
  gpg --edit-key KEY_ID
  toggle
  keytocard
  save
  ```

---

## 9. Troubleshooting

### Common fixes

```bash
# Reset agent
gpgconf --kill all
gpgconf --launch gpg-agent

# Debug
gpg-connect-agent -v

# Check card
gpg --card-status
```

### Pinentry issues

```bash
sudo pacman -S pinentry-gnome3   # GUI prompt
export PINENTRY_USER_DATA="USE_CURSES=1"  # Force terminal
```

---

## 10. Security Best Practices

1. **Use a hardware token** (YubiKey, Nitrokey)

2. **Rotate keys regularly** (every 1–2 years)

3. **Backup keys securely** (encrypted USB/offline)

4. **Revoke compromised keys immediately**

   ```bash
   gpg --gen-revoke KEY_ID > revoke.asc
   ```

5. **Minimize attack surface**

   ```bash
   echo "disable-scdaemon" >> ~/.gnupg/gpg-agent.conf
   ```

---

## GPG-Agent vs SSH-Agent

| Feature                | GPG-Agent           | SSH-Agent         |
| ---------------------- | ------------------- | ----------------- |
| Hardware token support | ✅ Excellent         | ❌ Limited         |
| Key expiration         | ✅ Built-in          | ❌ Manual rotation |
| Forwarding security    | ✅ Controlled        | ⚠️ Higher risk    |
| Multiple identities    | ✅ Subkey management | ⚠️ Manual setup   |
| Audit logging          | ✅ Via GPG commands  | ❌ Minimal         |

---

💡 **Pro Tip:** Pair with `pass` for seamless password + key management:

```bash
sudo pacman -S pass
pass init "GPG_KEY_ID"
```

With this setup, you get **enterprise-grade security** while keeping Git operations smooth. The upfront configuration effort pays off with long-term safety and maintainability.
