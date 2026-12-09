---
title: Install
order: 1
summary: Install kohaku-cli on your machine
---

You can download a ready-to-run [GitHub release](https://github.com/kassandraoftroy/kohaku-cli/releases) or build `kohaku-cli` from source. The v0.1.12 release has bundles for **macOS Apple Silicon** and **Linux x86_64**.

## Option 1: Download a release

Download the archive for your platform from the [kohaku-cli releases page](https://github.com/kassandraoftroy/kohaku-cli/releases), then extract it. For v0.1.12, the archives are `kohaku-cli-v0.1.12-darwin-arm64.tar.gz` and `kohaku-cli-v0.1.12-linux-x64.tar.gz`.

From the directory where you want to keep the CLI, run one of these with the path to your downloaded archive:

```bash
# macOS Apple Silicon
tar -xzf /path/to/kohaku-cli-v0.1.12-darwin-arm64.tar.gz

# Linux x86_64
tar -xzf /path/to/kohaku-cli-v0.1.12-linux-x64.tar.gz
```

Then check the extracted executable:

```bash
./kohaku --version
```

The release bundles Node.js, dependencies, and proving assets. You do not need to clone the repository or run `npm install` or `npm run build` for this option.

## Option 2: Build from source

```bash
git clone https://github.com/kassandraoftroy/kohaku-cli.git
cd kohaku-cli
npm install
npm run build
```

(requires **Node.js 22+**)

`npm install` includes the Railgun, Tornado, and Privacy Pools proving circuits through `kohaku-artifacts`. You do not need to run a separate artifact download command.

> **Note:** for linux users you may get error on `npm run build` if so just follow the instructions from the error ("try `npm i` again after removing both package-lock.json and node_modules directory")

At this point you _could_ simply use `npm run dev:prod --` as the prefix to commands (e.g. `npm run dev:prod -- --version`) but you can only invoke the kohaku-cli from inside the root folder of the repo.

To use the `kohaku` command from anywhere on your machine with either install method, proceed to the next step.

## Put `kohaku` on your PATH

From the directory containing the extracted release executable, or from the `kohaku-cli` source directory after building, symlink the relevant file somewhere on your `PATH` as `kohaku`.

**Linux/MacOS**

```bash
# Downloaded release (from its extracted directory)
sudo ln -sf "$(pwd)/kohaku" /usr/local/bin/kohaku

# Built from source (from the kohaku-cli repository root)
sudo ln -sf "$(pwd)/bin/kohaku.mjs" /usr/local/bin/kohaku
```

Run only the line for the method you used.

Then check:

```bash
kohaku --version
```

should output **0.1.12 or later** (v0.1.12+ for this guide)

Writing `kohaku` to any directory on your PATH works. For example, use `~/.local/bin` instead of `/usr/local/bin`:

```bash
# Downloaded release
ln -sf "$(pwd)/kohaku" ~/.local/bin/kohaku

# Built from source
ln -sf "$(pwd)/bin/kohaku.mjs" ~/.local/bin/kohaku
```

Again, run only the line for your install method.

And just make sure you have/add this line to your `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Update

For a release install, download and extract the newer archive from [GitHub Releases](https://github.com/kassandraoftroy/kohaku-cli/releases), then update your `kohaku` symlink if its location changed. For a source install, sync with the latest `main` branch of the repository, then run `npm install` and `npm run build`. Check the result with `kohaku --version`.

If your wallet predates v0.1.0, read [Upgrading to 0.1.0](./upgrading-to-0.1.0.html) before your first private sync.



