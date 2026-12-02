---
name: outage-time-log
description: "Checks an outage log for time order. Use when asking for an outage credit or writing down a power cut."
license: MIT
---

# Outage times

The restore time is after the start time.

This is for People recording when a utility went out and came back. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the entries with clock times in the order they happened.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "at": "01:10",
      "note": "Power went out"
    },
    {
      "at": "03:40",
      "note": "Power came back"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the log in time order.

Ask: Ship it, or change it?
