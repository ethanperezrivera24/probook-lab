[← Back to overview](../../README.md)

# The squished clock

## Symptoms

After I customized the desktop, the clock in the top bar lost the space between the date and the time:

```
Dec 2920:26
```

## Fix

I had changed the theme, extensions, and fonts by then, so any of them could have caused it. I started with the font, since it was the quickest to undo. Switching the interface font back to Ubuntu's brought the space back:

```
Dec 29  20:30
```

## What I think happened

My best guess is that GNOME uses a special wide space there instead of a normal one, and the font I picked didn't include it. I haven't confirmed that, but changing only the font fixed it.
