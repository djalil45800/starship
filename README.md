# Starship Prompt

Minimal, single-line prompt matching the Tokyo Night aesthetic.

## Prompt structure

```
~/path/to/dir =>   main => 
```

## Modules

| Module | Style | Description |
|---|---|---|
| `directory` | Bold `#7aa2f7` (blue) | Truncated to 3 parent dirs, shows tilde for home, `=>` separator |
| `git_branch` | Bold `#9ece6a` (green) | Git branch with  icon, `=>` separator |
| `custom.error_msg` | Bold `#f7768e` (red) | Exit code shown as ` exit N` when previous command fails |

## Behaviour

- `add_newline = false` — prompt stays on the same line as output
- No hostname, user, or time — keeps it minimal
- Error code only appears on non-zero exit
