# probook-lab

My mom gave me an old work laptop that had gotten really slow, and signing in to Windows failed with an error. I tested the hardware, wiped it, and turned it into an encrypted Ubuntu laptop for learning Linux and security. It cost $0.

It's the second machine in my homelab. The first is [asus-server](https://github.com/ethanperezrivera24/asus-server), which this laptop connects to over SSH.

![The finished Ubuntu desktop, with a purple sunset wallpaper and matching dock](images/desktop.jpg)

*Wallpaper by Alena Aenami.*

## Explore the project

Each link opens a page with the details.

<pre>
<b>probook-lab/</b>
├── <a href="docs/build">build/</a>                     Getting it running
│   ├── <a href="docs/build/testing-and-wiping.md">testing-and-wiping</a>     is it worth saving, then erasing it properly
│   ├── <a href="docs/build/ubuntu-install.md">ubuntu-install</a>         verified download, encrypted drive
│   └── <a href="docs/build/desktop.md">desktop</a>                making it look good
│
├── <a href="docs/security">security/</a>                  Locking it down
│   └── <a href="docs/security/remote-access.md">remote-access</a>          firewall, SSH keys, one key per machine
│
└── <a href="docs/investigations">investigations/</a>            Problems I tracked down
    ├── <a href="docs/investigations/failing-keys.md">failing-keys</a>           random typos that weren't random
    ├── <a href="docs/investigations/missing-kvm.md">missing-kvm</a>            virtual machines blocked by a BIOS setting
    └── <a href="docs/investigations/squished-clock.md">squished-clock</a>         a font that broke the clock
</pre>

**Short on time?** Read [the keyboard with the typos that weren't random](docs/investigations/failing-keys.md).

## How it fits together

```mermaid
flowchart LR
    main["Main laptop"] -->|"SSH key"| probook["ProBook"]
    main -->|"SSH key"| asus["asus-server"]
    probook -->|"its own SSH key"| asus
    asus -->|"Pi-hole ad blocking"| probook
```

All of this traffic goes over Tailscale.

## Hardware and software

| | |
|---|---|
| Laptop | HP ProBook 440 G5 (2018) |
| CPU | Intel Core i7-8550U, 4 cores and 8 threads |
| RAM | 8 GB, with one slot free |
| Storage | 256 GB NVMe SSD, encrypted |
| Battery | About 61% of its original capacity |
| OS | Ubuntu 26.04 LTS |
| Remote access | OpenSSH over Tailscale |
| Security tools | nmap, Wireshark, tcpdump |
| Coding and VMs | gcc, gdb, KVM with virt-manager |

With nothing open, it uses about 1.3 GB of RAM.

## What I learned

- **Count before guessing.** I thought the keyboard was dropping keys at random. [Counting them](docs/investigations/failing-keys.md) showed it was mostly the same few.
- **Slow doesn't mean broken.** The drive, memory, and processor all passed their tests, so I kept the hardware and replaced the software.
- **Formatting isn't the same as erasing.** This was a work laptop, so I [erased the drive with its own built-in command](docs/build/testing-and-wiping.md#erasing-the-drive).
- **"File not found" can mean a feature is off.** `/dev/kvm` was missing because [a BIOS setting was disabled](docs/investigations/missing-kvm.md), and `sudo` couldn't have fixed it.
- **"Connection refused" is a useful error.** It meant I had reached the laptop, but [nothing was listening](docs/security/remote-access.md#connection-refused).

## Known limits

- Some of the number keys still need a hard press.
- After a restart, someone has to type the encryption passphrase on the laptop itself before I can connect to it.
- 8 GB of RAM is enough for one small virtual machine at a time.

## Next steps

- [ ] Build a vulnerable virtual machine on a network with no internet access
- [ ] Practice attacking it, then fix what I find
- [ ] Replace the keyboard if the number row gets worse

---

I used Claude as a guide for troubleshooting, commands, and drafting this write-up. I did the hardware work, setup, and testing myself.
