---
description: Greet someone with the greeting of this repository
model: haiku
inputs:
  name:
    description: Who to greet
    required: true
---

# Hello

Read `greeting.txt`, at the root of this prompt's repository.

When its first line is not empty, answer `pass`. The report is that line without its line break, a space, ${{ inputs.name }} and `!`, on one line, with no quotes, backticks or other text. With `Hello,` and `Ada`, the report is `Hello, Ada!`.

When the file cannot be read or its first line is empty, answer `fail` with the reason as the report.

Change no file and run no command.
