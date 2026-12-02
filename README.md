# outage-time-log

People recording when a utility went out and came back.

The restore time is after the start time.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/outage-time-log
```

Manual:

```bash
cp -r skills/outage-time-log ~/.claude/skills/outage-time-log
```

## Command

```bash
python skills/outage-time-log/scripts/check.py check skills/outage-time-log/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
