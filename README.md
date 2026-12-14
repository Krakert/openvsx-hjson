# Hjson for VSCodium / Open VSX

This package adds Hjson syntax highlighting to VSCodium, Eclipse Theia, Gitpod and any other editor that uses the [Open VSX Registry](https://open-vsx.org).

It is a repackaging of [hjson/vscode-hjson](https://github.com/hjson/vscode-hjson) by Christian Zangl (laktak), published to Open VSX. The grammar is unchanged.

For details on Hjson (`*.hjson`) see [hjson.github.io](https://hjson.github.io/).

## Installation

- Open the Extensions view (`Ctrl+Shift+X`)
- Search for **Hjson** (publisher `krakert`)
- Click **Install**

Or install a `.vsix` manually: `codium --install-extension hjson-<version>.vsix`.

## Building and publishing

```sh
npm install
npm run package                     # creates hjson-<version>.vsix
npx ovsx create-namespace krakert -p <token>   # first time only
npx ovsx publish hjson-<version>.vsix -p <token>
```

Get a token at https://open-vsx.org/user-settings/tokens (requires signing the Eclipse publisher agreement).
