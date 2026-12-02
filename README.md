# focus-block

People protecting one block of deep work.

One focus block is at least 90 minutes. Meetings stay outside it.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/focus-block
```

Manual:

```bash
cp -r skills/focus-block ~/.claude/skills/focus-block
```

## Command

```bash
python skills/focus-block/scripts/check.py check skills/focus-block/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
