---
name: auth-doc-list
description: "Checks a prior-authorization packet list against the documents you have. Use when listing what you will send an insurer."
license: MIT
---

# Prior auth documents

Every document is one you already have. This does not decide medical care.

This is for People gathering papers they already have for an approval. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the allowed list from the source document, then the items you want to keep.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "allowed": [
    "referral",
    "clinic notes",
    "insurance card",
    "lab printout"
  ],
  "picked": [
    "referral",
    "clinic notes",
    "insurance card"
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

Show the kept items. Anything not on the source list stays off.

Ask: Ship it, or change it?
