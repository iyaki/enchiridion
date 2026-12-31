---
title: "bashly-framework/bashly: Bash command line framework and CLI generator"
notion_id: 44754f1c-7d23-815d-98a0-f28d932fd448
notion_url: https://app.notion.com/p/bashly-framework-bashly-Bash-command-line-framework-and-CLI-generator-44754f1c7d23815d98a0f28d932fd448
last_edited: 2026-12-31T04:58:00.000Z
source_url: https://github.com/bashly-framework/bashly
tags: ["Tool", "GitHub", "English", "Command Line", "Shell/Bash", "Docker", "Ruby", "Developer Tools"]
---
![image](https://github.com/bashly-framework/bashly/raw/master/support/img/bashly-logo.svg)

Create feature-rich bash scripts using simple YAML configuration

## [bashly.dev](https://bashly.dev/)

---

![image](https://github.com/bashly-framework/bashly/raw/master/support/demo/cast.gif)

![image](https://camo.githubusercontent.com/54f670b13d91fde421d134cc850f15d8069633e8d430d182e528d833f647a1d4/68747470733a2f2f7265706f636172642e64616e6e7962656e2e636f6d2f7376672f626173686c792e737667)

Bashly is a command line application (written in Ruby) that lets you
generate feature-rich bash command line tools.

Bashly lets you focus on your specific code, without worrying about command line
argument parsing, usage texts, error messages and other functions that are
usually handled by a framework in any other programming language.

It is available both as a [ruby gem](https://rubygems.org/gems/bashly) and as
a [docker image](https://hub.docker.com/r/dannyben/bashly).

## Documentation

- [Bashly Homepage](https://bashly.dev/)
- [Examples](https://github.com/bashly-framework/bashly/tree/master/examples#bashly-examples)
- [Bashly AI Assistant](https://bashly.dev/chat)

## How it works

1. You provide a YAML configuration file, describing commands, sub-commands,
arguments, and flags. Running `bashly init` creates an initial sample YAML
file for you ([example](https://github.com/bashly-framework/bashly/tree/master/examples/minimal#bashlyyml)).
2. Bashly then automatically generates a bash script (when you run
`bashly generate`) that can parse and validate user input, provide help
messages, and run your code for each command.
3. Your code for each command is kept in a separate file, and can be merged
again if you change it ([example](https://github.com/bashly-framework/bashly/blob/master/examples/minimal/src/root_command.sh)).

## Features

Bashly is responsible for:

- Generating a **single, standalone bash script**.
- Generating a **human readable, shellcheck-compliant and shfmt-compliant script**.
- Generating **usage texts** and help screens, showing your tool's arguments, flags and commands (works for sub-commands also).
- Parsing the user's command line and extracting:
- Preventing your script from running unless the command line is valid.
- Providing you with a place to input your code for each of the functions your tool performs, and merging it back to the final script.
- Providing you with additional (optional) framework-style, standard library functions:
- Auto-generating **markdown and man page documentation** for your script.

## Contributing / Support

If you experience any issue, have a question or a suggestion, or if you wish
to contribute, feel free to [open an issue](https://github.com/bashly-framework/bashly/issues) or
[start a discussion](https://github.com/bashly-framework/bashly/discussions).

Visit the [_How to contribute_](https://github.com/bashly-framework/bashly/blob/master/CONTRIBUTING.md#how-to-contribute) page for more information.
