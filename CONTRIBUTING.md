# Contributing

adicTTY is a fork of [Carlos Felipe's Velocitty](https://github.com/carlosxfelipe/velocitty) that adds support for the [Kli](https://github.com/pacmanalx/kli) agent.

- **Kli support, or anything that only happens in this fork:** open an [issue here](https://github.com/pacmanalx/adictty/issues).
- **Bugs that also happen in the original:** report them [there](https://github.com/carlosxfelipe/velocitty/issues), following [its contribution guide](https://github.com/carlosxfelipe/velocitty/blob/master/CONTRIBUTING.md). Fixes reach this fork when it is updated from the original.

Before opening a pull request, run `cargo fmt --check`, `cargo check` and `cargo test`, and say which platforms you tested on.

## Updating from the original

```bash
git remote add upstream https://github.com/carlosxfelipe/velocitty.git   # only once
git fetch upstream
git merge upstream/master
```

After a new original release, set the version in `Cargo.toml` and `Cargo.lock` to `<original version>+kli.1`.
