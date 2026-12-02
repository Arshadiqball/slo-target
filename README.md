# slo-target

People writing a service objective that can be missed on purpose.

The target is in range. The window is one of the three. The sentence includes the target number.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/slo-target
```

Manual:

```bash
cp -r skills/slo-target ~/.claude/skills/slo-target
```

## Command

```bash
python skills/slo-target/scripts/check.py check skills/slo-target/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
