# Phase 1: Ubuntu Server
I created an Ubuntu Server VM on MAC, key-only SSH, installed a web page with a firewall. I used SSH to manage this. 
Environment: macOS host, UTM (Apple Virtualization), Ubuntu Server LTS

# Skills demonstrated
### 1. Virtualization and server install
- ARM64 Ubuntu Server, no GUI
- Practiced using snapshots before major changes
  
### 3. SSH key authentication
- Used Ed25519 key pair on Mac with passphrase: ssh-keygen -t ed25519
- Installed public key on server with ssh-copy-id, appends to ~/.ssh/authorized_keys
- This set up does not allow for brute force guessing, the private key stays on the device

### 4. SSH server hardening
-Wrote a config file /etc/ssh/sshd_config.d/00-hardening.conf; 00- ensures the file is used first
-Use sudo sshd -t and sudo sshd -T to make safe changes

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
Banner /etc/issue.net
MaxAuthTries 3
LoginGraceTime 30
```

### 5. Key verification with fingerprints
- A fingerprint is a short hash of a key
- Use ssh-keygen -lf to confirm the server holds my key and confirms I'm connecting to the real server

### 6. Services and logs (systemd)
- Installed nginx web server and used systemctl commands status, start, stop and restart.
- Read logs with journalctl -u nginx and reviewed live results tail -f /var/log/nginx/access.og

### 7. Firewall and ports (ufw)
- Enabled ufo allowing only SSH (port 22) and HTTP (port 80)
- Checked listening ports with sudo ss -tulpn

### Version control (Git and GitHub)
- Set up Git with a separate GitHub SSH key and verified GitHub's host fingerprint on first connect.
- Used .gitignore to keep private keys and secrets out of a public repo.

## SSH Hardening File Breakdown

| setting | purpose |
|---|---|
| `PasswordAuthentication no` | uses key only |
| `KbdInteractiveAuthentication no` | closes prompt route |
| `PermitRootLogin no` | no direct root login |
| `Banner /etc/issue.net` | legal warning |
