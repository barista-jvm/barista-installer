# barista-installer

Installer script for [barista-jvm/barista](https://github.com/barista-jvm/barista).

## Usage

### HTTPS (default)

```bash
curl -fsSL https://raw.githubusercontent.com/barista-jvm/barista-installer/main/bin/barista-installer | bash
```

### SSH

```bash
USE_SSH=1 curl -fsSL https://raw.githubusercontent.com/barista-jvm/barista-installer/main/bin/barista-installer | bash
```

## Configuration

| Variable | Default | Description |
|---|---|---|
| `BARISTA_ROOT` | `~/.barista` | Directory to install barista into |
| `BARISTA_GIT_TAG` | `main` | Branch or tag to clone |
| `USE_SSH` | — | Set to any value to clone via SSH instead of HTTPS |
| `BARISTA_DEBUG` | — | Set to any value to enable `set -x` debug tracing |

## Requirements

- `git`
- `ssh` (only when `USE_SSH` is set)

## License

[MIT](LICENSE)
