---
name: focus-block
description: "At least one focus block lasts 90 minutes, and no meeting overlaps it. Use when planning a day, a calendar, or a deep work block."
license: MIT
---

# Focus block

One focus block is at least 90 minutes. Meetings stay outside it.

This is for People protecting one block of deep work. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the blocks and the meetings in 24-hour times.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "blocks": [
    {
      "kind": "focus",
      "start": "09:00",
      "end": "11:00"
    }
  ],
  "meetings": [
    {
      "start": "13:00",
      "end": "13:30"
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

Show the focus block.

Ask: Ship it, or change it?
