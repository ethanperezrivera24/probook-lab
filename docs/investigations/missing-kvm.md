[← Back to overview](../../README.md)

# The missing /dev/kvm

## Symptoms

KVM lets Linux run virtual machines at close to full speed. After installing it, I checked that it was ready:

```
$ ls -l /dev/kvm
ls: cannot access '/dev/kvm': No such file or directory
```

I tried again with `sudo` and got the same error.

## Cause

This wasn't a permissions problem, so `sudo` couldn't help. Linux only creates `/dev/kvm` when the processor's virtualization feature is available, and it was turned off in the BIOS.

## Fix

I turned on **Virtualization Technology (VTx)** in the BIOS and restarted:

```
$ ls -l /dev/kvm
crw-rw----+ 1 root kvm 10, 232 Dec 29 18:30 /dev/kvm
```

The file is owned by the `kvm` group, which is why I had to add my user to it.
