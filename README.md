# hk

The generic formatters and validations we use across repositories, as an [hk](https://hk.jdx.dev) configuration with the [mise](https://mise.jdx.dev) tools it needs and a GitHub Action that runs it.

`<sha>` below is a full 40-character commit SHA; hk reads a shorter one as a tag name.

## hk

In `hk.pkl`:

```pkl
amends "hk:/git/github.com/medalyst/hk@<sha>/config.pkl"

import "hk:/Builtins.pkl"

steps {
  ["eslint"] = Builtins.eslint
}
```

Amend a shared check with `["name"] { … }`; `["name"] = new { … }` replaces it. [`config.pkl`](config.pkl) lists the hooks and the checks.

Workflows are checked against `.github/workflows/actions.lock`. Create it with `hk fix --step gh-actions-lock --all`, which needs `gh auth login`.

## mise

In a mise config file such as `.config/mise/conf.d/hk.toml`:

```toml
include = "git::https://github.com/medalyst/hk.git//tools.toml?ref=<sha>"
```

## GitHub Action

See [`.github/workflows/hk.yml`](.github/workflows/hk.yml), with `uses: medalyst/hk@<sha>` instead of `uses: ./`. The inputs are in [`action.yml`](action.yml).
