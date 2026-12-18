# Project rules for Claude

## What this is

SilverMealHeuristic is a Java example that calculates the Silver-Meal lot sizing heuristic. There is
no build system in the repository, the two source files are the product. `README.md` is the user
documentation.

- `SilverMeal.java`: the `calculate` method in package `silvermeal`, plus the period validation.
- `Main.java`: a set of `check*` methods that run the heuristic against known demand data and print
  the results, each line carries the expected value as a comment.

## Building and running

```bash
javac silvermeal/SilverMeal.java silvermeal/Main.java
java silvermeal.Main
```

## Known quirks

- **The expected results are inline comments** in `Main.java` (for example `//200 correct`). They are
  the regression oracle for this example, keep them in step if the calculation changes.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
