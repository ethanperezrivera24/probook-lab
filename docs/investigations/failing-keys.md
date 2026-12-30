[← Back to overview](../../README.md)

# The typos that weren't random

## Symptoms

Letters kept going missing while I typed, starting in the Ubuntu installer. It looked random to me, so I assumed it was about timing and not about specific keys.

My other old laptop [had a similar problem](https://github.com/ethanperezrivera24/asus-server/blob/main/docs/investigations/battery-fault.md) caused by a dead battery, so I couldn't rule that out here either.

## Counting the misses

I typed the same line five times. It uses every letter and digit:

```
the quick brown fox jumps over the lazy dog 1234567890
```

![Five lines of typing with many letters and numbers missing](../../images/typing-before.jpg)

Then I compared each line with the original:

| Keys | Times missed out of 5 |
|---|---|
| `g` `1` `2` `3` `7` `9` | 5 |
| `k` `6` | 4 |
| `j` | 3 |
| `y` `p` | 2 |
| `4` `8` `b` `v` | 1 |
| All other keys | 0 |

I was wrong about it being random. A timing problem should also hit the letters I type most, but `e` and `o` never failed, while `g` failed every time.

## Narrowing it down

I pressed each bad key slowly. They all worked, but only when I pressed hard. That pointed to dirt or wear under those keys, and away from Linux, the battery, or a loose cable.

## Result

I cleaned around the keys without opening the laptop and ran the same test again:

![The same five lines with almost every letter present, but some numbers still missing](../../images/typing-after.jpg)

| | Before | After |
|---|---|---|
| Letters missed | 18 | 1 |
| Numbers missed | 31 of 50 | 20 of 50 |

The letters are basically fixed. In the second test, `3` and `6` still failed every time, so those are probably worn out. If they get worse, I'll replace the keyboard.
