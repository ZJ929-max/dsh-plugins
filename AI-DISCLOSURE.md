# AI disclosure

This repository is a distribution layer, not a plugin implementation. Its files were drafted by an AI coding agent running inside DeepSeek Harness, under human direction.

What that means concretely:

- `package.json`, `patches/*.yml`, `index.json`, the CI files, and these documents were written in a human–agent dialogue.
- The six patch files are **copies** of the insert blocks in the plugins' own `cordis.patch.yml`. They are compared against the plugin repositories at the commits named in each patch header; one member (`dsh-aegis`) names its entry `dsh-aegis/plugin` while the pack uses the package name, and the comparison proves both resolve to the same file through the package's `exports`. The method lives in `scripts/check-patch-parity.mjs` and runs in CI's repin/validate passes.
- `index.json` and the patch set are validated on every push and every scheduled run by this repository's `scripts/validate.mjs` (structure + three-way consistency); the index is also checked for reachable, non-stale pins by `scripts/check-pins.sh`.
- No plugin source code was modified by this repository.

What it does not mean:

- It is not a claim that every plugin behaves correctly. The metapackage has been installed from GitHub into a test profile and the published repositories exist; what each plugin does at runtime remains its own repository's responsibility.
- It is not a substitute for reading the plugins' own disclosures. `dsh-view-image` invokes external decoders; `dsh-bili-peek` makes network requests when called.
- Where a number or a URL is quoted, it came from the repository state at the time of writing; commits are pinned so the quotes stay checkable.

If you find a defect in this layer, please open an issue with the exact command and the observed output. Defects in a plugin belong in that plugin's repository.
