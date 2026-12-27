# My config

Bootstrap my terminal, tmux, and LazyVim configuration with Homebrew.

On macOS or Linux:

```sh
git clone https://github.com/NicoGrassetto/dotfiles.git
cd dotfiles
./install.sh
```

macOS also installs the configured desktop applications; Linux installs the command-line environment.

Neovim automatically opens Snacks Explorer at the project root on startup and auto-reloads files changed externally.
It includes Markdown/MDX linting, Prettier formatting, MDX language-server support, and YAML tooling.

Neovim plugin versions are pinned in `lazy-lock.json`. The installer copies this lockfile
into `~/.config/nvim` and runs `:Lazy restore` instead of updating plugins.
After an intentional `:Lazy update`, copy your local lockfile back into this repository to update the pins.

tmux automatically balances adjacent panes when the terminal window is resized,
resetting manually adjusted pane proportions.