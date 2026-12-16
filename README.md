# Sweat grammar

This TextMate grammar highlights [Sweat](https://github.com/taserob/sweat-lang) source files in VS Code and other editors that support TextMate grammars. Sweat is an open-source native systems language. The public repository contains the compiler, standard library, [language specification](https://github.com/taserob/sweat-lang/blob/main/SPEC.md) and [formal grammar](https://github.com/taserob/sweat-lang/blob/main/docs/grammar.lark).

| Setting | Value |
|---|---|
| File extension | `.swt` |
| Language ID | `sweat` |
| TextMate scope | `source.sweat` |
| Grammar | [sweat.tmLanguage.json](syntaxes/sweat.tmLanguage.json) |
| Example | [job_digest.swt](samples/job_digest.swt) |

## Try it in VS Code

Clone this repository and open a new VS Code window with the grammar enabled.

```sh
git clone https://github.com/taserob/grammar.git
cd grammar
code --extensionDevelopmentPath="$PWD" samples/job_digest.swt
```

Use **Developer: Inspect Editor Tokens and Scopes** to inspect the highlighted text. For diagnostics, completion and navigation, see the [Sweat language extension](https://github.com/taserob/sweat-lang/tree/main/editors/vscode).

## Releases and maintenance

[Download Sweat](https://sweat.sh/downloads/) and check the sample with `sweat check samples/job_digest.swt`. The syntax rules and language configuration track the [public editor sources](https://github.com/taserob/sweat-lang/tree/main/editors/vscode). File issues about highlighting [here](https://github.com/taserob/grammar/issues).

[MIT license](LICENSE) · Tase Technologies
