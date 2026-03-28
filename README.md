# setup-plz

GitHub Action to install and cache the [plz](https://plzplz.org) task runner.

## Usage

```yaml
steps:
  - uses: k88hudson/setup-plz@v1

  - run: plz test
```

### Pin a version

```yaml
- uses: k88hudson/setup-plz@v1
  with:
    version: "0.0.17"
```

## Inputs

| Input | Description | Default |
|---|---|---|
| `version` | Version to install (e.g. `0.0.17`) | `latest` |

## Outputs

| Output | Description |
|---|---|
| `version` | The resolved version that was installed |

## Caching

The binary is cached by version and platform. When `version` is `latest`, the action resolves the current latest release and uses that as the cache key, so a new release automatically invalidates the cache.
