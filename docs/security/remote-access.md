[← Back to overview](../../README.md)

# Firewall and SSH

I wanted to reach this laptop from my main one, without leaving SSH open to everyone else on the Wi-Fi.

## Connection refused

My first attempt failed:

```
ssh: connect to host <tailscale-ip> port 22: Connection refused
```

I had already allowed SSH through the firewall, so I expected it to work. "Refused" meant I had reached the laptop, but nothing was listening on that port. Ubuntu Desktop doesn't come with an SSH server, so I installed one:

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

## Keys only

I copied my key over, made sure it worked, and then turned off password logins in `/etc/ssh/sshd_config.d/00-hardening.conf`:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```bash
sudo sshd -t && sudo systemctl restart ssh
```

`sshd -t` checks the settings for mistakes first, so a typo doesn't lock me out.

## Removing the firewall rule

I then deleted the rule that allowed SSH. Tailscale accepts traffic from my own devices before ufw's rules run, so I can still connect. Everyone else on the same Wi-Fi is blocked, which matters more for a laptop I take to campus than for a server that stays in one place.

## One key per machine

The ProBook also connects to [asus-server](https://github.com/ethanperezrivera24/asus-server). I made it a new key instead of copying my main laptop's. If I ever lose this laptop, I can remove its key from the server without affecting anything else.

The server only accepts keys, so the ProBook couldn't add its own. My main laptop could already reach both, so I used it to pass the **public** key along:

```powershell
$key = ssh pooski-probook "cat ~/.ssh/id_ed25519.pub"
ssh asus-server "echo '$key' >> ~/.ssh/authorized_keys"
```

The private key never left the ProBook.
