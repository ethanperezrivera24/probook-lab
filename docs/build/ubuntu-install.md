[← Back to overview](../../README.md)

# Installing Ubuntu

## Why Ubuntu

I considered making Kali the main system, since it comes with security tools already installed. I went with Ubuntu because this is a laptop I'll use regularly, and I can install the tools I need or run Kali in a virtual machine.

## Checking the download

I compared the file's SHA-256 hash with the one Ubuntu publishes before using it:

```powershell
Get-FileHash "$HOME\Downloads\ubuntu-26.04.1-desktop-amd64.iso" -Algorithm SHA256
```

They matched, so I wrote it to a USB drive with Rufus.

## Encrypting the drive

I turned on full-disk encryption (LUKS) during the install. This laptop travels with me, and it can log in to my server. Without the passphrase, someone who steals it while it's off can't read the drive.

The tradeoff is that it asks for the passphrase every time it starts, before the network is up. I can't restart it remotely and get back in.

## Tools

```bash
sudo apt install nmap wireshark tcpdump gdb build-essential virt-manager
sudo usermod -aG libvirt,kvm,wireshark $USER
```

Being in the `wireshark` group lets me capture traffic without running all of Wireshark as root. Wireshark reads untrusted data, so a bug in it would do a lot more damage with root access.
