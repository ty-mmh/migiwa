---
name: char-count
description: Count the characters in a text file, with and without spaces and line breaks. Use when someone asks how long a text is.
---

# char-count

Counts characters rather than bytes, so Japanese text and emoji come out right.

## Prerequisites

Python 3.9 or later. No packages are needed.

## Usage

```sh
python3 -c "import sys; t = open(sys.argv[1], encoding='utf-8').read(); print(len(t), len(''.join(t.split())))" FILE
```

The first number counts every character, including spaces and line breaks. The second leaves them out.

## Reporting

Give both numbers and say which is which.
