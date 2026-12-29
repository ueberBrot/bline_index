# Working on bline_index

This is a Blood package (`package.blood` and `.blood` files). Read `.agents/skills/blood/SKILL.md` before you change Blood code. `blood guide list` shows the topics of the built-in guide.

Before you finish, run:

```sh
blood check --all-errors
blood lint
blood test
```

A Stop hook runs the same commands when `.blood` files have uncommitted changes. Blood 0.0.26 has no formatter, so match the code around your change.

- Do not commit symlinks. Blood refuses to install a package from a Git repository that contains one. That is why `CLAUDE.md` and `.claude/skills/blood/SKILL.md` are small files that point to the real ones.
- Write examples as tests in `examples/*_tests.blood`, each with its own namespace. A `main` that prints needs the `Stdio` capability, and then everyone who installs the library must grant it.
- Keep `caps: []`. The library must not need a capability.
- `Index.offset` must stay the inverse of `Index.position`. The tests compare every function with `Model`, a slow count that does not use the library. If you change a rule or an error, change it in `Model` first.
- `first_wrong_answer` checks one text with every offset, line and column, for all units. Use it for new texts. It runs on every short text, on line breaks and characters at each place around the edges of 16, 32 and 64 byte blocks, and on long random texts.
- `Index.new` reads blocks of 64 bytes. A block with a non-ASCII character ends before a character that does not fit, so no character is split between two blocks. The lookups depend on this.
- If you change the blocks or add a fast path to `Index.new`, add its cases to `note_cases`. The random test fails if no text reaches a case. The property tests use the package `verify`, which is a test dependency only.
- A lookup must not scan the text, and `Index.new` must read it only once. Two tests fail if they take too many steps.
- If you change the behavior, update the doc comments and the README.
- If you change `toolchain` in `package.blood`, run `blood pkg update` and add the new checksums to `.github/blood-checksums.txt`. The version of `verify` follows the compiler version.
- After a change in `.github/`, run `actionlint` and `zizmor .github`.
- Do not push, tag or publish without approval from the maintainer.
