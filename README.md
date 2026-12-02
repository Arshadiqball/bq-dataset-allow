# bq-dataset-allow

People querying a dataset the project owns.

Every dataset is on the project list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/bq-dataset-allow
```

Manual:

```bash
cp -r skills/bq-dataset-allow ~/.claude/skills/bq-dataset-allow
```

## Command

```bash
python skills/bq-dataset-allow/scripts/check.py check skills/bq-dataset-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
