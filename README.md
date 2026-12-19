# YuniQ1 Homebrew Tap

Official Homebrew tap for [Linkee Vault (`lkv`)](https://github.com/YuniQ1/vault) — a zero-knowledge secret vault built for AI coding agents.

## Install

```bash
brew install yuniq1/tap/lkv
```

Or tap first:

```bash
brew tap yuniq1/tap
brew install lkv
```

## Quick Start

```bash
lkv init
lkv import-env .env --as my-app --create-example
lkv exec my-app -- your-command
```
