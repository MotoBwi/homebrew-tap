# MotoBwi Homebrew tap

## RemoveMacAI

Turn off Apple Intelligence on a Mac and delete its models. Source: [MotoBwi/RemoveMacAI](https://github.com/MotoBwi/RemoveMacAI).

```sh
brew install --cask motobwi/tap/removemacai
```

If Homebrew says the tap isn't trusted, run `brew trust motobwi/tap` and try again.

Before uninstalling, run `removemacai revert` to undo the changes RemoveMacAI made. Then:

```sh
brew uninstall --cask removemacai
```

Needs an Apple silicon Mac and macOS 15 (Sequoia) or later.
