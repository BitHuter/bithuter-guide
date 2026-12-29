# Contributing

Bug reports, clearer wording and better translations are all welcome. For a larger change, please open an issue first so we can agree on it before you spend time on it.

## Find your way around the code

Open `bithuter-guide.html` in any text editor. The top of the file explains what is where:

| Part | What is in it |
| --- | --- |
| 1 | Version number, starting language, and settings for the browser, including the rule that blocks the network |
| 2 | Looks: colours, sizes and spacing |
| 3 | Page: the boxes and buttons |
| 4 | Words on the screen, in Thai and English |
| 5 | Program: plate models, text to dots, and dots back to text |
| 6 | Built-in files: drawings, word list and fonts |

### Where to change common things

| To change | Go to |
| --- | --- |
| Version number | Part 1, the line `<meta name="version" content="...">` |
| Starting language | Part 1, the line `<meta name="start-language" content="...">`. Use `th` or `en`. |
| Main colours and fonts | The top of Part 2, under `:root` |
| Words on the screen | Part 4 |
| Plate models | Part 5.1, the list `PLATE_MODELS`. A new plate also needs a drawing in Part 6. The first plate in the list is the one chosen at the start. |

## Rules for the code

- Keep everything in the one file `bithuter-guide.html`. Do not add a build step or a library.
- Do not add anything that uses the network, or that saves what people type.
- Do not change how text becomes dots. Plates that are already punched must stay readable.
- Write code and comments in English that a non-developer can follow. Thai belongs only in text shown on the screen.
- Add every new sentence to Part 4 in both Thai and English.

## Test your change

Open the file in a browser and try these. The results must match.

| Mode | Type this | Values | CS |
| --- | --- | --- | --- |
| Text (A7), ODD | `BITS` | 194, 73, 84, 211 | 50 |
| Recovery words (B39) | `paper garden zoo anchor` | 1280, 766, 2048, 68 | 64 |

Then switch to **Read**, click the same dots, and check that you get the same text back. Do this in both languages and on a narrow window.

## Commit messages

We strongly recommend following [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) and the style below. It keeps the history easy to read. If a message is a little off, that is fine: we may suggest a new wording or adjust it when we merge.

```text
<type>: <subject>
```

1. **Pick one of these types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` or `revert`.
2. **Leave out the scope.** Write `fix: ...` rather than `fix(reader): ...`.
3. **Start the subject with a lowercase letter.** Keep capitals for proper names, such as GitHub, Thai or BitHüter.
4. **Leave out the full stop** at the end of the subject.
5. **Use the present tense.** Write "add" rather than "added" or "adds".
6. **Put file names and commands in backticks** where it helps, such as `README.md` or `git clone`.
7. **Leave out the body** when the subject already says enough. Add one when it helps to explain why.
8. **Write the body as a list**, with each line starting with `- `. Each line follows the same style as the subject: lowercase first letter, present tense and no full stop.

| Recommended | Better to avoid | Why |
| --- | --- | --- |
| `feat: add English text` | `feat(ui): add English text` | has a scope |
| `fix: keep the text when the language changes` | `fix: Keep the text when the language changes.` | capital letter and full stop |
| `docs: explain how to check the file on Windows` | `docs: explained how to check the file` | past tense |

A file name in the subject looks like this:

```text
docs: update the fingerprint in `README.md`
```

A message with a body looks like this:

```text
fix: keep the text when the language changes

- save people from typing a long phrase again
- clear the text only when the mode changes
```

## Working with AI

You may use AI tools. You are still responsible for every line you submit.

If AI did most of the work, you can say so by ending the commit message with an `Assisted-by` line and the name of the model. This is optional. If you worked with AI but wrote the change yourself, you can leave it out.

```text
fix: show the CS warning when the box is empty

Assisted-by: Claude Opus 5.6
```

## Release a new version

For maintainers. Every change to `bithuter-guide.html` changes its fingerprint, so do these together:

1. Raise the version number in Part 1 of `bithuter-guide.html`.
2. Update the version and the SHA-256 in `README.md`.
3. Put the same file and the same SHA-256 on [bithuter.com/d](https://bithuter.com/d).
