---
name: slo-target
description: "The target is a percent from 90 to 99.99, the window is 7, 28, or 30 days, and the sentence includes that percent. Use when writing an SLO, an error budget, or a reliability target."
license: MIT
---

# SLO target

The target is in range. The window is one of the three. The sentence includes the target number.

This is for People writing a service objective that can be missed on purpose. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the target percent, the window, and one sentence a teammate can repeat.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "name": "checkout availability",
  "target": 99.9,
  "window": "28d",
  "sentence": "Checkout availability is 99.9 percent over 28 days."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the sentence.

Ask: Ship it, or change it?
