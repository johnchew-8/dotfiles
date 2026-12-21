# dotfiles

dotfiles tracked using Tuckr.

## Prerequisites

CLI prerequisites are managed with [Homebrew](https://brew.sh) - the committed Brewfiles are the source of truth for the tool list:

- [`Brewfile`](Brewfile) - cross-platform tools
- [`Brewfile.macos`](Brewfile.macos) - macOS-only casks (installed on macOS only)

```fish
make deps
```

>[!WARNING]
> For Linux, make deps will fail if VS Code is not installed first to then be able to install the extensions.

`make deps` locates `brew` across the standard prefixes (`/opt/homebrew`, `/usr/local`, `/home/linuxbrew/.linuxbrew`) and runs `brew bundle install`. It is idempotent - safe to re-run on existing machines, anything already installed is skipped. Brewfiles list the minimum set - nothing is uninstalled.

> Linux: Homebrew's installer requires a `sudo` password with `build-essential`, `curl` and `git` preinstalled. Not supported on Alpine/musl.

## New device setup

Clone the repo

```fish
cd ~/.dotfiles
make bootstrap
```

`make bootstrap` installs the CLI prerequisites via Homebrew (`make deps`) and then deploys all symlinks (`make deploy`). Both steps are idempotent - safe to re-run. Plugins are not installed - see below.

`make deploy` and `make restow` only link files - they never install packages.

## Profiles (personal vs work)

Tuckr [profiles](https://raphgl.github.io/Tuckr/fundamentals/profiles.html) keep private dotfiles repo (`dotfiles_work`) alongside this one on the work machine. This repo is the **default** profile; the work profile lives at `~/.dotfiles_work` and deploys with the `work` flag.

On the work machine, both profiles must be deployed together: `make deploy` + `make deploy-work`. The work repo owns its own `deps`, `deploy` and `restow` targets - the `*-work` targets here delegate to it.

```fish
tuckr ls profiles         # lists: work (when ~/.dotfiles_work exists)
make deploy               # deploy default profile (this repo)
make deploy-work          # deploy work profile (~/.dotfiles_work)
make restow-work          # redeploy work profile
make bootstrap-work       # bootstrap, then work profile bootstrap (fresh work machine)
tuckr -p work status      # inspect work profile symlinks
```

Rules that keep both profiles conflict-free:

- The work repo may only contain paths this repo does not own (e.g. it owns `~/.config/git/config-work`, **NOT** `~/.config/git/config`). Two profiles never merge file contents.
- Shared behavior stays single-sourced here on `main`; the work repo holds work-only deltas.
- Per-machine tweaks belong in `~/.config/fish/config.local.fish` (untracked, sourced by `config.fish`).

## Adding a new dotfile

Layout: `Configs/<group>/.config/<app>/` for XDG apps, `Configs/<group>/` for home-directory files (`.bashrc`, `.profile`, `.zshrc`).

1. Place file in the matching group using `mv`
2. Run `make deploy` to symlink
3. Commit

## Per-tool setup

### Git delta

Git is configured to use `delta` as its pager. It is installed via the Brewfile (`make deps`); the brew binary wins on `PATH`.

### mise (language runtimes)

Language runtimes are managed by [mise](https://mise.jdx.dev), not Homebrew. Versions live in [`Configs/mise/.config/mise/config.toml`](Configs/mise/.config/mise/config.toml) as prefixes (for example `node = "26"`), so `mise upgrade` never crosses a major version without a config change. Global CLI tools (uv, pixi, go-task, nx, azure-cli, cargo-cache) stay in the Brewfile.

```fish
mise install                  # install the configured versions
brew outdated; mise outdated  # check both sources
brew upgrade && mise upgrade  # upgrade both sources
```

`brew vulns` will not cover mise-managed runtimes.

### Global gitignore

A global ignore for OS/editor cruft ships at `Configs/git/.config/git/ignore`. `make deploy` symlinks it to `~/.config/git/ignore`, which Git reads automatically ([XDG default](https://docs.github.com/en/get-started/git-basics/ignoring-files#configuring-ignored-files-for-all-repositories-on-your-computer)).

### Fisher plugin manager:

```fish
curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher
fisher update   # installs plugins from tracked fish_plugins
```

Plugins tracked in [`fish_plugins`](Configs/fish/.config/fish/fish_plugins): [fzf.fish](https://github.com/PatrickF1/fzf.fish)

### Fish (secrets):

```fish
# Edit and add your own API keys / tokens - for agentic code
$EDITOR ~/.config/fish/config.local.fish
```

### tmux (tpm plugins):

Open tmux, press `prefix + I` to install plugins via tpm. To resync:

```fish
cd ~/.dotfiles
make restow
```

Note: tmux launches `fish` from `PATH` (no hardcoded shell path), so fish must be on `PATH` before starting tmux.
