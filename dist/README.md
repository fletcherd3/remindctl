# universal binary smoke test

Not for merge. Drops a locally-built `remindctl` universal binary on this
branch so a second machine can pull it via git and verify the `x86_64` slice
actually runs on Intel.

## what's here

- `remindctl` — Mach-O universal (`x86_64 arm64`), ad-hoc signed,
  identifier `com.steipete.remindctl`. Built from the changes on
  `ci/universal-macos-binary`.
- `remindctl-macos.zip` — same binary, packaged the way the release
  workflow ships it.

## run it on the intel mac

```bash
git clone -b dist/universal-binary-test git@github.com:fletcherd3/remindctl.git
cd remindctl

# only needed if gatekeeper complains (cloning via git usually doesn't quarantine)
xattr -dr com.apple.quarantine dist/remindctl

./dist/remindctl --version
file dist/remindctl   # expect: Mach-O universal binary with 2 architectures
```

First run will prompt for Reminders (and optionally Location) permission via
TCC — that's normal.

## caveats

- ad-hoc signed only, not notarised (matches the current official release).
- delete this branch once the smoke test is done; the binary shouldn't live
  in git history.
