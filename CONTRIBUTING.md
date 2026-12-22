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

After merging a new original release, update `VELOCITTY_BASE` in `src/app_state.rs`. The About window shows it.

## Versions and releases

adicTTY has its own version number, separate from Velocitty's:

- **Patch** (`1.0.1`): only fixes.
- **Minor** (`1.1.0`): new features, or a new Velocitty release merged in.
- **Major** (`2.0.0`): something that people already use stops working or changes, such as the settings format.

To publish a version:

1. Set it in `Cargo.toml` and `Cargo.lock`, and describe it at the top of [CHANGELOG.md](CHANGELOG.md).
2. Merge that into `master`.
3. Tag the merge and push only that tag:

   ```bash
   git tag -a v1.0.0 -m "adicTTY 1.0.0"
   git push <remote> v1.0.0
   ```

The [release workflow](.github/workflows/release.yml) runs the tests, builds the macOS and Linux packages with their SHA-256 sums, and creates a **draft** release. Check the files, then publish the draft on GitHub.
