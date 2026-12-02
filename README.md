# rabbit-queue-allow

People publishing to a queue that exists.

Every queue is on the broker list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/rabbit-queue-allow
```

Manual:

```bash
cp -r skills/rabbit-queue-allow ~/.claude/skills/rabbit-queue-allow
```

## Command

```bash
python skills/rabbit-queue-allow/scripts/check.py check skills/rabbit-queue-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
