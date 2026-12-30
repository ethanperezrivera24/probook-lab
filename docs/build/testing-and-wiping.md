[← Back to overview](../../README.md)

# Testing it, then wiping it

## What was wrong

The laptop was very slow, and logging in to Windows failed with:

> User Profile Service failed the sign-in.

From the recovery command prompt, I could see that the profile folder was missing `NTUSER.DAT`, the file that holds a user's Windows settings. Windows can't load a profile without it.

## Was the hardware worth keeping?

I ran HP's built-in diagnostics (F2 at startup) before deciding:

| Part | Result |
|---|---|
| SSD | Passed SMART and the short self-test, 6% wear |
| Processor | Passed |
| Memory | Passed the quick test |
| Battery | Only showed a "non-HP battery" warning, with no health result |

Nothing failed, so the slowness was most likely Windows. Later, `upower` on Ubuntu gave me the battery answer HP's test didn't: it holds about 29 of its original 48 Wh.

## Updating the BIOS

The BIOS was from March 2018 and had never been updated. I put HP's update on a USB drive from another computer and installed it from the BIOS menu, with the charger plugged in the whole time. That took it from version 01.02.05 to 01.31.00.

## Erasing the drive

I checked with my mom that nothing on it was needed, then ran **Secure Erase** from the BIOS.

A normal format mostly marks the space as free, so old files can sometimes be recovered. Secure Erase tells the SSD to clear itself. That mattered here because it used to be a work laptop.
