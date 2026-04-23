# Naive Plugin

External plugin package for `3x-ui` plugin manager.

## Contents

- `manifest.json` - plugin registration manifest
- `daemon/` - standalone `naive-plugind` source code

## Build daemon

```bash
cd plugins/naive/daemon
go mod tidy
go build -o naive-plugind .
```

## Install binary on panel host

```bash
install -Dm755 ./naive-plugind /usr/local/bin/naive-plugind
```

## Manifest notes

- `baseUrl` must match plugin daemon listen address.
- Set `authToken` and mirror it with daemon token env if running remotely.
- `NAIVE_PLUGIN_DB_ROOT` controls where plugin stores runtime state/config (defaults to current directory).

