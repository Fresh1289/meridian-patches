# Meridian Patches

OTA patch channel for [Meridian](https://github.com/Fresh1289/meridian).

When Meridian's built-in diagnostics panel detects a known issue, it checks this repo for available fixes. Patches can apply config changes, update prompts, or trigger app updates — without requiring users to manually download a new version.

## Patch Types

| Type | What it does | Requires restart? |
|------|-------------|-------------------|
| `config` | Writes/updates config in `~/.meridian/` | Sometimes |
| `prompt` | Updates agent system prompts or templates | No |
| `update` | Triggers auto-updater to specific version | Yes |
| `notice` | Shows instructions to the user | No |

## Structure

```
patches.json          — manifest of all available patches
prompts/              — hot-patchable prompt overrides
configs/              — hot-patchable config overrides
notices/              — user-facing notices
```

## Adding a patch

1. Add an entry to `patches.json`
2. If needed, add supporting files to `prompts/`, `configs/`, or `notices/`
3. Push to main — Meridian apps will pick it up on next diagnostics run
