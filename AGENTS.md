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
- `Index.offset` must stay the inverse of `Index.position`. Two property tests check this. They also compare `position` and `offset_clamped` with a slow count from the start of the text. They use the package `verify`, which is a test dependency only.
- A lookup must not scan the text. The test "a lookup does not scan the text" fails if a lookup takes too many steps.
- If you change the behavior, update the doc comments and the README.
- If you change `toolchain` in `package.blood`, run `blood pkg update` and add the new checksums to `.github/blood-checksums.txt`. The version of `verify` follows the compiler version.
- After a change in `.github/`, run `actionlint` and `zizmor .github`.
- Do not push, tag or publish without approval from the maintainer.
