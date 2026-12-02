# auth-doc-list

People gathering papers they already have for an approval.

Every document is one you already have. This does not decide medical care.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/auth-doc-list
```

Manual:

```bash
cp -r skills/auth-doc-list ~/.claude/skills/auth-doc-list
```

## Command

```bash
python skills/auth-doc-list/scripts/check.py check skills/auth-doc-list/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
