# workflow-name-shape

People naming a GitHub Actions workflow file.

The filename is lowercase and ends with .yml.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/workflow-name-shape
```

Manual:

```bash
cp -r skills/workflow-name-shape ~/.claude/skills/workflow-name-shape
```

## Command

```bash
python skills/workflow-name-shape/scripts/check.py check skills/workflow-name-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
