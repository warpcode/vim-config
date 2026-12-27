# Personal Neovim Configuration (`warpcode/vim-config`)

A modular, Lua-based Neovim configuration managed with [`lazy.nvim`](https://github.com/folke/lazy.nvim), focused on PHP/web, Python, Lua, shell, SQL, and Docker/Terraform workflows.

## Table of Contents

- [Architecture & Directory Layout](#architecture--directory-layout)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Makefile Installation](#makefile-installation)
  - [Manual Symlink (Non-Destructive)](#manual-symlink-non-destructive)
  - [Docker Image Workflow](#docker-image-workflow)
- [Core Settings & Filetype Overrides](#core-settings--filetype-overrides)
- [Plugin Inventory](#plugin-inventory)
  - [Plugin Manager & Core Utilities](#plugin-manager--core-utilities)
  - [UI, Themes & Fonts](#ui-themes--fonts)
  - [AI & Copilot](#ai--copilot)
  - [Autocompletion & Snippets](#autocompletion--snippets)
  - [LSP Servers & Tooling](#lsp-servers--tooling)
  - [Formatters & Linters](#formatters--linters)
  - [Treesitter](#treesitter)
  - [Navigation, Search & File Browser](#navigation-search--file-browser)
  - [Git / Version Control](#git--version-control)
  - [Database](#database)
  - [Debugging & Testing](#debugging--testing)
- [Keybindings](#keybindings)
  - [Core & Navigation](#core--navigation)
  - [LSP, Diagnostics & Formatting](#lsp-diagnostics--formatting)
  - [AI & Copilot Mappings](#ai--copilot-mappings)
  - [Version Control (Git)](#version-control-git)
  - [Debugging](#debugging)
  - [Autocompletion, Snippets & Telescope](#autocompletion-snippets--telescope)
  - [Filetype-Local & Optional Module Mappings](#filetype-local--optional-module-mappings)
  - [Command-Line Abbreviations](#command-line-abbreviations)
- [Custom User Commands](#custom-user-commands)
- [Autocommands](#autocommands)
- [Snippets](#snippets)
- [Formatting, Linting & Repo Config](#formatting-linting--repo-config)
- [Health Check, Testing & CI](#health-check-testing--ci)
- [Troubleshooting & Known Issues](#troubleshooting--known-issues)

---

## Architecture & Directory Layout

```text
.
├── init.lua                                  # Entrypoint; calls require('warpcode')
├── lazy-lock.json                            # Lockfile pinning all 65 lazy.nvim plugins
├── Makefile                                  # Dependency install, symlink, clean, and test targets
├── Dockerfile                                # Debian bookworm-slim container image with pre-synced plugins
├── package.json                              # Node.js deps (neovim, yarn) and VS Code snippet manifest
├── requirements.txt                          # Python deps (pynvim, virtualenv)
├── .luarc.json                               # lua_ls workspace config
├── .stylua.toml                              # StyLua formatting rules
├── .dockerignore                             # Excludes .git and .github from Docker build context
├── .gitignore                                # Ignores swap/undo, lockfiles, caches, and .env*
├── after/ftplugin/                           # Per-filetype local option and keymap overrides (12 files)
│   ├── css.vim
│   ├── gitcommit.lua
│   ├── javascript.vim
│   ├── json.vim
│   ├── lua.vim
│   ├── netrw.vim
│   ├── php.vim
│   ├── python.vim
│   ├── scss.vim
│   ├── typescript.vim
│   ├── vim.vim
│   └── yaml.vim
├── plugin/
│   └── tmp.vim                               # Commented-out Vimscript playground/scratchpad
├── snippets/                                 # Local snippet definitions
│   ├── all/file.json
│   ├── martini-html.json
│   ├── martini-php.json
│   └── martini-php.snippets
├── lua/warpcode/
│   ├── init.lua                              # Loads settings, autocommands, keymaps, plugins
│   ├── settings.lua                          # Leaders, globals, editor options, diagnostics, netrw defaults
│   ├── keymaps.lua                           # Global keymaps & default keymap-actions callbacks
│   ├── health.lua                            # Native :checkhealth warpcode implementation
│   ├── autocommands/init.lua                 # Highlight-on-yank & dynamic relative line numbers
│   ├── utils/
│   │   ├── keymap-actions.lua                # Priority-ordered, buffer-aware action dispatcher
│   │   ├── priority-queue.lua                # Priority queue with dead-buffer pruning & caching
│   │   ├── commands.lua                      # Hierarchical buffer-local command builder & completer (unused)
│   │   └── terminal.lua                      # Floating terminal helper (not required at startup)
│   └── plugins/
│       ├── init.lua                          # Loads bootstrap and setup
│       ├── bootstrap.lua                     # Clones lazy.nvim (stable) with shell-error handling
│       ├── setup.lua                         # lazy.nvim setup (inline specs + 13 grouped modules)
│       └── plugin/
│           ├── ai.lua                        # CopilotChat.nvim & github/copilot.vim
│           ├── autocomplete/
│           │   ├── init.lua                  # nvim-cmp, LuaSnip, snippet loaders, cmp sources
│           │   └── sources/
│           │       ├── gh_issues.lua         # Custom gitcommit source via `gh` (currently commented out)
│           │       └── spell.lua             # Custom spell-suggest source (currently commented out)
│           ├── db.lua                        # vim-dadbod / vim-dadbod-ui / completion
│           ├── debug/init.lua                # nvim-dap, dap-ui, mason-nvim-dap, virtual text, vim-test
│           ├── file-browser.lua              # nvim-tree.lua
│           ├── fonts.lua                     # nvim-web-devicons (gated by vim.g.have_nerd_font)
│           ├── formatters/
│           │   ├── init.lua                  # conform.nvim, format-on-save, :FormatToggle
│           │   └── servers.lua               # Formatter map & Mason package name mapping
│           ├── linters/
│           │   ├── init.lua                  # nvim-lint autocommands
│           │   └── servers.lua               # Linter map, Mason ignore list, phpcs args override
│           ├── lsp/
│           │   ├── init.lua                  # nvim-lspconfig, Mason, neodev, lspkind, lspsaga, lsp_signature
│           │   └── servers.lua               # Configured LSP server definitions (11 servers)
│           ├── telescope.lua                 # telescope.nvim & extensions
│           ├── themes.lua                    # nvim-base16 & catppuccin (active: catppuccin-mocha)
│           ├── treesitter.lua                # nvim-treesitter & companion plugins
│           └── version-control.lua           # vim-fugitive, vim-rhubarb, gitsigns.nvim
├── tests/warpcode/                           # Plenary Busted unit test specs (10 files)
│   ├── health_spec.lua
│   ├── keymaps_spec.lua
│   ├── settings_spec.lua
│   ├── terminal_spec.lua
│   ├── plugins/
│   │   ├── bootstrap_spec.lua
│   │   ├── lsp_spec.lua
│   │   └── plugin/formatters/init_spec.lua
│   └── utils/
│       ├── commands_spec.lua
│       ├── keymap-actions_spec.lua
│       └── priority-queue_spec.lua
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    └── workflows/build_and_test.yml          # GitHub Actions workflow
```

### Startup & Action Dispatch

1. [`init.lua`](init.lua) invokes `require('warpcode')`.
2. [`lua/warpcode/init.lua`](lua/warpcode/init.lua) loads, in order: `warpcode.settings`, `warpcode.autocommands`, `warpcode.keymaps`, and `warpcode.plugins`.
3. [`lua/warpcode/plugins/bootstrap.lua`](lua/warpcode/plugins/bootstrap.lua) clones `folke/lazy.nvim` (`--branch=stable`) into `stdpath('data') .. '/lazy/lazy.nvim'` if missing. If `git clone` fails (`vim.v.shell_error ~= 0`), it echoes the error, waits for a keypress, and exits with status `1`.
4. [`lua/warpcode/plugins/setup.lua`](lua/warpcode/plugins/setup.lua) registers inline utility plugins and imports all 13 grouped modules under `lua/warpcode/plugins/plugin/`.
5. Keybindings in [`lua/warpcode/keymaps.lua`](lua/warpcode/keymaps.lua) delegate through [`lua/warpcode/utils/keymap-actions.lua`](lua/warpcode/utils/keymap-actions.lua) backed by [`lua/warpcode/utils/priority-queue.lua`](lua/warpcode/utils/priority-queue.lua). Plugins register higher-priority or buffer-local callbacks via `addCall(name, fn, priority, buffer, payload, uniqid)` so keymaps stay decoupled from plugins:
   - `fs.file_tree` / `fs.find_buffer`: `netrw` fallback (priority `0`) overridden by `nvim-tree.lua` (priority `10`).
   - `diagnostics.buffer` / `diagnostics.workspace`: quickfix/loclist fallback (priority `0`) overridden by `telescope.nvim` (priority `20`).
   - `lsp.format`: `vim.lsp.buf.format` on `LspAttach` (priority `10`) overridden by `conform.nvim` (priority `50`).
   - `lsp.code_action` / `lsp.rename`: `vim.lsp.buf` on `LspAttach` (priority `10`) overridden by `lspsaga.nvim` (priority `15`).
   - `PQueue:filterInvalidBuffers()` prunes unloaded buffers with per-pass `nvim_buf_is_loaded` caching. Calling an unimplemented action emits a `WARN` notification (`"<name> is not imlemented"`).

[`lua/warpcode/utils/commands.lua`](lua/warpcode/utils/commands.lua) provides a reusable hierarchical buffer-local user command runner and tab completer (`M.run`, `M.complete`, `M.register`, `M.deregister`) supporting nested `children`, dynamic `params`/`children` callbacks, and escaped-space argument splitting. It is currently unit-tested but not wired into any active command.

---

## Prerequisites

### Neovim Version

- **Recommended: Neovim 0.11+ (or nightly)**. [`lua/warpcode/plugins/plugin/lsp/init.lua`](lua/warpcode/plugins/plugin/lsp/init.lua) uses `vim.lsp.config(...)`, which was introduced in Neovim 0.11.
- Note: [`lua/warpcode/health.lua`](lua/warpcode/health.lua) currently checks only `vim.fn.has('nvim-0.9.0') == 1`.

See the [official Neovim installation guide](https://github.com/neovim/neovim/blob/master/INSTALL.md#install-from-package) for platform-specific instructions.

### Required & Checked Tools

| Category | Tools | Where Required / Checked |
|---|---|---|
| `Makefile` pre-flight (`EXECUTABLES`) | `curl`, `tar`, `npm`, `php`, `nvim`, `zsh`, `pip3` | Checked unconditionally in [`Makefile`](Makefile) before running any target |
| Core plugin/build tools | `git`, `node`, `rg` (`ripgrep`), `make`, C/C++ compiler (`gcc`/`g++`), `unzip`, clipboard tool (e.g. `xclip` on Linux) | `lazy.nvim` bootstrap, Telescope `live_grep` & `telescope-fzf-native.nvim`, LuaSnip `install_jsregexp`, Treesitter compilation, Mason extraction |
| `:checkhealth warpcode` tools | `git`, `rg`, `fd`, `lazygit` | Checked in [`lua/warpcode/health.lua`](lua/warpcode/health.lua) (missing tools report warnings) |
| Optional / feature-specific | `gh` (GitHub CLI), `python3`, `lua`, `cargo` (Rust), `go` | `gh` is used by the inactive `gh_issues` cmp source; language runtimes support LSPs/tooling |

### Python & Node.js Dependencies

- [`requirements.txt`](requirements.txt): `pynvim`, `virtualenv` (installed via `pip3 install -r requirements.txt`).
- [`package.json`](package.json): `neovim` (`latest`), `yarn` (`latest`) (installed via `npm ci` when `package-lock.json` exists, otherwise `npm i`). `package-lock.json` is ignored by `.gitignore`.

### Nerd Font

[`lua/warpcode/settings.lua`](lua/warpcode/settings.lua) sets `vim.g.have_nerd_font = true` by default. It controls:

- Loading `nvim-tree/nvim-web-devicons` ([`fonts.lua`](lua/warpcode/plugins/plugin/fonts.lua))
- `mini.statusline` icons ([`setup.lua`](lua/warpcode/plugins/setup.lua))
- `vim-dadbod-ui` icons (`vim.g.db_ui_use_nerd_fonts`, [`db.lua`](lua/warpcode/plugins/plugin/db.lua))
- `lazy.nvim` UI icons (falls back to Unicode icons when `false`, [`setup.lua`](lua/warpcode/plugins/setup.lua))

### Optional Runtime Configuration

- **GitHub Copilot**: [`lua/warpcode/plugins/plugin/ai.lua`](lua/warpcode/plugins/plugin/ai.lua) sets `vim.g.copilot_enabled = os.getenv('IS_WORK') == '1'`. Set `IS_WORK=1` in your environment to enable automatic Copilot inline suggestions.
- **Intelephense license**: [`lua/warpcode/plugins/plugin/lsp/servers.lua`](lua/warpcode/plugins/plugin/lsp/servers.lua) reads the first line of `~/intelephense/licence.key` if the file exists.

### Platform Package Examples

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install build-essential git curl php nodejs npm python3 python3-pip ripgrep fd-find unzip zsh xclip gh

# macOS (Homebrew)
brew install git curl php node python ripgrep fd lazygit zsh gh
brew install --cask font-hack-nerd-font

# Arch Linux
sudo pacman -S base-devel git curl php nodejs npm python python-pip ripgrep fd lazygit unzip zsh github-cli ttf-hack-nerd

# Fedora
sudo dnf install gcc gcc-c++ make git curl php nodejs npm python3 python3-pip ripgrep fd-find lazygit unzip zsh gh
```

*(Windows is not supported by the `Makefile`; use WSL2 if running on Windows.)*

---

## Installation

### Makefile Installation

```bash
make install
```

> **Warning:** `make install` depends on `link`, which depends on `clean`. `make clean` runs:
> ```bash
> rm -rf ~/.cache/nvim ~/.config/nvim ~/.local/share/nvim
> ```
> Back up any existing Neovim config, plugins, or Mason data before running `make install` or `make link`.

All targets in [`Makefile`](Makefile):

| Target | Command / Dependencies | Description |
|---|---|---|
| `install` | `update-python-packages update-node-modules link` | Full installation (deps + destructive clean + symlink) |
| `update-python-packages` | `pip3 install -r requirements.txt` | Installs Python dependencies (`pynvim`, `virtualenv`) |
| `update-node-modules` | If `package-lock.json` exists: `npm update \|\| true`, then `npm ci`; otherwise `npm i` | Installs Node.js dependencies (`neovim`, `yarn`) |
| `link` | `clean`, then `test -h ~/.config/nvim \|\| ln -s "$(ROOT_DIR)" ~/.config/nvim` | Cleans Neovim dirs and symlinks this repo to `~/.config/nvim` |
| `clean` | `rm -rf ~/.cache/nvim ~/.config/nvim ~/.local/share/nvim` | Deletes Neovim cache, config, and data directories |
| `test` | `nvim --headless -c "PlenaryBustedDirectory tests/"` | Runs unit tests via `plenary.nvim` |

*Platform check caveat:* [`Makefile`](Makefile) rejects Windows and only accepts `uname -s` = `Linux` with `uname -p` = `x86_64`, or `Darwin` with `uname -p` matching `arm*`. Linux `arm64`, Intel Macs, and Linux distros where `uname -p` prints `unknown` must use the manual symlink method below.

### Manual Symlink (Non-Destructive)

```bash
mv ~/.config/nvim ~/.config/nvim.bak  # optional backup
ln -s "$(pwd)" ~/.config/nvim
pip3 install -r requirements.txt      # optional Python provider deps
npm install                           # optional Node.js provider deps
nvim                                  # bootstraps lazy.nvim and syncs plugins
```

Inside Neovim, run `:Lazy sync` if needed, `:TSUpdate`, and wait for `mason-tool-installer.nvim` (starts 3 seconds after launch) to install LSP servers, linters, and formatters.

### Docker Image Workflow

[`Dockerfile`](Dockerfile) builds a `debian:bookworm-slim` image with Neovim (arch-aware GitHub release tarball for `amd64` / `arm64`), Node.js (from NodeSource), `gh` CLI, Python 3, `ripgrep`, `cmake`, `jq`, and `build-essential`. The build context excludes `.git` and `.github` via [`.dockerignore`](.dockerignore).

Build arguments:

| Arg | Default | Description |
|---|---|---|
| `NEOVIM_VERSION` | *(empty → latest)* | Empty or `latest` pulls latest release; `nightly` pulls nightly tag; otherwise pulls `v${NEOVIM_VERSION}` (e.g. `0.11.0`) |
| `NODE_MAJOR` | `20` | NodeSource major version |
| `USER_UID` | `1000` | Container user UID |
| `USER_GID` | `1000` | Container user GID |
| `USER_NAME` | `dev` | Container username |

During the image build, config files are copied to `/home/${USER_NAME}/.config/nvim/` and the following run headless:

```dockerfile
RUN nvim --headless -c "Lazy sync" -c "qa!"
RUN nvim --headless -c "TSInstallSync all" -c "qa!"
RUN nvim --headless -c "MasonToolsInstallSync" -c "qa!"
```

Default `WORKDIR` is `/workdir` and default `CMD` is `["nvim"]`.

```bash
# Build with default settings
docker build -t warpcode-nvim .

# Build matching host UID/GID, custom username, and nightly Neovim
docker build \
  --build-arg USER_UID="$(id -u)" \
  --build-arg USER_GID="$(id -g)" \
  --build-arg USER_NAME=dev \
  --build-arg NEOVIM_VERSION=nightly \
  --build-arg NODE_MAJOR=22 \
  -t warpcode-nvim .

# Run with the current directory mounted into /workdir
docker run -it --rm -v "$(pwd):/workdir" warpcode-nvim

# Optional: enable Copilot auto-suggestions
docker run -it --rm -e IS_WORK=1 -v "$(pwd):/workdir" warpcode-nvim nvim /workdir
```

*Note:* [`Dockerfile`](Dockerfile) does **not** install `php`, `fd`, `lazygit`, `requirements.txt`, or `package.json` dependencies.

---

## Core Settings & Filetype Overrides

### Global Settings ([`lua/warpcode/settings.lua`](lua/warpcode/settings.lua))

| Area | Settings |
|---|---|
| Leaders & globals | `mapleader = ' '`, `maplocalleader = ' '`, `vim_home = stdpath('config')`, `vim_source` (resolved dir of `init.lua`), `have_nerd_font = true` |
| Backups & undo | `backup = false`, `undofile = true`, `history = 10000`, `undolevels = 1000` |
| Buffers & splits | `autoread = true`, `hidden = true`, `splitright = true`, `splitbelow = true`, `clipboard = 'unnamedplus'` |
| Diagnostics | Float and virtual text formatted as `[<source>] <message>` |
| Indentation | `autoindent = true`, `smartindent = true`, `smarttab = true`, `tabstop = 4`, `softtabstop = 0`, `shiftwidth = 4`, `expandtab = true`, `breakindent = true` |
| Search | `ignorecase = true`, `smartcase = true`, `hlsearch = true`, `incsearch = true`, `inccommand = 'split'` |
| Scrolling | `wrap = false`, `scrolljump = 1`, `scrolloff = 999` (cursor centered vertically), `sidescrolloff = 15`, `sidescroll = 1` |
| UI & whitespace | `guicursor = 'n-v-i-c:block-Cursor'`, `number = true`, `relativenumber = false` (toggled by autocmds), `cursorline = true`, `redrawtime = 10000`, `linebreak = true`, `ruler = true`, `showcmd = true`, `showmatch = true`, `showmode = false`, `signcolumn = 'yes'`, `colorcolumn = '80,120'`, `list = true`, `listchars = { tab = '» ', trail = '·', nbsp = '␣', eol = '¬', extends = '>', precedes = '<' }` (`indent-blankline` appends `space:⋅` and `eol:↴`) |
| Misc | `mouse = 'a'`, `updatetime = 250` |
| `netrw` defaults | `netrw_banner = 1`, `netrw_preview = 1`, `netrw_liststyle = 3`, `netrw_browsesplit = 4`, `netrw_altv = 1`, `netrw_winsize = -40` *(disabled when `nvim-tree.lua` loads)* |

### Filetype Overrides (`after/ftplugin/`)

`b:did_ftplugin_warpcode` locks were removed (commit `f854ae1`) so switching filetypes within a single buffer reapplies settings cleanly.

| File | Overrides |
|---|---|
| [`after/ftplugin/css.vim`](after/ftplugin/css.vim) | `iskeyword+=@-@`, `expandtab`, `shiftwidth=2`, `tabstop=4`, `softtabstop=2` |
| [`after/ftplugin/gitcommit.lua`](after/ftplugin/gitcommit.lua) | `spell = true`, `spelllang = { 'en_gb' }` |
| [`after/ftplugin/javascript.vim`](after/ftplugin/javascript.vim) | `expandtab`, `shiftwidth=2`, `tabstop=4`, `softtabstop=2` |
| [`after/ftplugin/json.vim`](after/ftplugin/json.vim) | `expandtab`, `shiftwidth=2`, `tabstop=4`, `softtabstop=2` |
| [`after/ftplugin/lua.vim`](after/ftplugin/lua.vim) | `expandtab`, `shiftwidth=2`, `tabstop=4`, `softtabstop=2` |
| [`after/ftplugin/netrw.vim`](after/ftplugin/netrw.vim) | `nonumber`, buffer-local normal `<c-a>` → `<cr>:wincmd W<cr>` |
| [`after/ftplugin/php.vim`](after/ftplugin/php.vim) | `iskeyword+=$`, `commentstring=//\ %s`, `php_sql_query = 1`, `php_html_in_strings = 1` |
| [`after/ftplugin/python.vim`](after/ftplugin/python.vim) | `expandtab`, `shiftwidth=4`, `tabstop=8`, `softtabstop=4`, `colorcolumn=79`, `formatoptions+=croq`, `cinwords=if,elif,else,for,while,try,except,finally,def,class,with` |
| [`after/ftplugin/scss.vim`](after/ftplugin/scss.vim) | `iskeyword+=@-@`, `expandtab`, `shiftwidth=2`, `tabstop=4`, `softtabstop=2` |
| [`after/ftplugin/typescript.vim`](after/ftplugin/typescript.vim) | `expandtab`, `shiftwidth=2`, `tabstop=4`, `softtabstop=2` |
| [`after/ftplugin/vim.vim`](after/ftplugin/vim.vim) | `commentstring=\"\ %s`, buffer-local normal `<leader><CR>` → `:so %<CR>` |
| [`after/ftplugin/yaml.vim`](after/ftplugin/yaml.vim) | `expandtab`, `shiftwidth=2`, `tabstop=4`, `softtabstop=2` |

---

## Plugin Inventory

All **65 plugins** pinned in [`lazy-lock.json`](lazy-lock.json) match the active specs under `lua/warpcode/plugins/`.

### Plugin Manager & Core Utilities

Defined in [`bootstrap.lua`](lua/warpcode/plugins/bootstrap.lua) and [`setup.lua`](lua/warpcode/plugins/setup.lua):

| Plugin | Notes |
|---|---|
| `folke/lazy.nvim` | Bootstrapped from `stable` branch |
| `j-hui/fidget.nvim` | LSP progress & notification toasts; sets `notification.override_vim_notify = true` |
| `bronson/vim-trailing-whitespace` | Highlights and strips trailing whitespace |
| `sudormrfbin/cheatsheet.nvim` | Searchable Vim/Neovim cheatsheet |
| `tpope/vim-abolish` | Smart case-preserving search/replace and coercion |
| `tpope/vim-surround` | Surround text-object editing |
| `vim-utils/vim-man` | Open CLI man pages inside Neovim |
| `numToStr/Comment.nvim` | Comment toggling (`opts = {}`) |
| `folke/which-key.nvim` | Keybinding popup (`event = 'VimEnter'`) |
| `echasnovski/mini.nvim` | Enables `mini.statusline` (`laststatus = 3`, custom location `ln:%l/%L co:%2v/%-2{virtcol("$") - 1}`) and `mini.indentscope` |
| `lukas-reineke/indent-blankline.nvim` | Indentation guides (`ibl`), sets `termguicolors = true`, defines `IndentBlanklineIndent1..6`, appends `space:⋅` and `eol:↴` to `listchars` |

### UI, Themes & Fonts

Defined in [`themes.lua`](lua/warpcode/plugins/plugin/themes.lua) and [`fonts.lua`](lua/warpcode/plugins/plugin/fonts.lua):

| Plugin | Notes |
|---|---|
| `catppuccin/nvim` (`catppuccin`) | `priority = 1000`; active colorscheme: `catppuccin-mocha` |
| `RRethy/nvim-base16` | `priority = 1000`; installed with colorscheme call commented out |
| `nvim-tree/nvim-web-devicons` | Loaded conditionally when `vim.g.have_nerd_font` is true |

### AI & Copilot

Defined in [`ai.lua`](lua/warpcode/plugins/plugin/ai.lua):

| Plugin | Notes |
|---|---|
| `CopilotC-Nvim/CopilotChat.nvim` | `branch = 'main'`, `event = 'VeryLazy'`, `context = 'buffers'`, `chat_autocomplete = false`, `auto_follow_cursor = false`, `show_help = false`, custom headers (`## User `, `## Copilot `, `## Error `) |
| `github/copilot.vim` | `event = 'InsertEnter'`, `lazy = false`, `copilot_enabled = (IS_WORK == '1')`, `copilot_node_command = 'node'`, `copilot_workspace_folders = { '~/src', '/workdir' }` |
| `nvim-lua/plenary.nvim` | Shared dependency (also used by Telescope & tests) |

### Autocompletion & Snippets

Defined in [`autocomplete/init.lua`](lua/warpcode/plugins/plugin/autocomplete/init.lua):

| Plugin | Notes |
|---|---|
| `hrsh7th/nvim-cmp` | `event = 'InsertEnter'`, `completeopt = 'menu,menuone,noinsert'`, `ghost_text = false` |
| `L3MON4D3/LuaSnip` | Builds `make install_jsregexp` on non-Windows when `make` exists; calls `luasnip.loaders.from_lua.lazy_load()` |
| `rafamadriz/friendly-snippets` | Lazy-loaded via `luasnip.loaders.from_vscode` |
| `honza/vim-snippets` | Lazy-loaded via `luasnip.loaders.from_snipmate` |
| `hrsh7th/cmp-buffer` | Buffer words source |
| `hrsh7th/cmp-calc` | Math expression source |
| `hrsh7th/cmp-cmdline` | Command-line source |
| `hrsh7th/cmp-emoji` | Emoji source |
| `hrsh7th/cmp-nvim-lsp` | LSP source (also provides `default_capabilities()`) |
| `hrsh7th/cmp-nvim-lua` | Neovim Lua API source |
| `hrsh7th/cmp-omni` | Omnifunc source |
| `hrsh7th/cmp-path` | Filesystem path source |
| `ray-x/cmp-treesitter` | Treesitter source |
| `saadparwaiz1/cmp_luasnip` | LuaSnip source |

Active source configuration:

- **Default insert sources**: `nvim_lsp`, `luasnip`, `treesitter`, `calc`, `emoji`, `path`. Menu labels via `lspkind` (if loaded) or fallback: `[buf]`, `[calc]`, `[snip]`, `[LSP]`, `[lua]`, `[omni]`, `[fs]`, `[ts]`, otherwise `[<source>]`.
- **`gitcommit`**: `buffer` *(custom sources [`gh_issues.lua`](lua/warpcode/plugins/plugin/autocomplete/sources/gh_issues.lua) and [`spell.lua`](lua/warpcode/plugins/plugin/autocomplete/sources/spell.lua) exist but are commented out)*.
- **`sql`, `mysql`, `plsql`**: `vim-dadbod-completion`, `buffer`.
- **`:` cmdline** (`autocomplete = false`): `path`, `cmdline`. *(`/` cmdline setup is commented out.)*

### LSP Servers & Tooling

Defined in [`lsp/init.lua`](lua/warpcode/plugins/plugin/lsp/init.lua) and [`lsp/servers.lua`](lua/warpcode/plugins/plugin/lsp/servers.lua):

| Plugin | Notes |
|---|---|
| `neovim/nvim-lspconfig` | `priority = 50`; uses Neovim 0.11 `vim.lsp.config`, extends capabilities with `cmp_nvim_lsp.default_capabilities()`, guards `client.server_capabilities` before `documentHighlightProvider` autocmds |
| `williamboman/mason.nvim` | Package manager for LSPs, DAP adapters, linters, formatters |
| `williamboman/mason-lspconfig.nvim` | Bridges Mason and `vim.lsp.config` / auto-enables servers |
| `WhoIsSethDaniel/mason-tool-installer.nvim` | `run_on_start = true`, `start_delay = 3000`, `auto_update = false`; installs all 11 LSPs + 4 Mason-managed linters + 6 formatters (**21 tools total**) |
| `nvimtools/none-ls.nvim` | Installed as a dependency (no `.setup()` call configured) |
| `folke/neodev.nvim` | Neovim Lua API completion/types (`opts = {}`) |
| `onsails/lspkind-nvim` | `mode = 'symbol_text'` + VS Code Dark-style `CmpItem*` highlight groups |
| `glepnir/lspsaga.nvim` | Sets `code_action.extend_gitsigns` when `gitsigns` is available; overrides `lsp.code_action` and `lsp.rename` at priority `15` |
| `ray-x/lsp_signature.nvim` | `floating_window = true`, `hint_enable = true` |

Configured LSP servers ([`lsp/servers.lua`](lua/warpcode/plugins/plugin/lsp/servers.lua)):

| Server | Custom Config |
|---|---|
| `bashls` | Default |
| `dockerls` | Default |
| `emmet_ls` | Default |
| `html` | Default |
| `intelephense` | Reads optional license key from `~/intelephense/licence.key` |
| `jsonls` | Default |
| `lua_ls` | `Lua.completion.callSnippet = 'Replace'`, `Lua.telemetry.enable = false` |
| `pylsp` | Default |
| `sqlls` | `root_dir`: `.sqllsrc.json` or Git ancestor via `lspconfig.util` |
| `ts_ls` | Default |
| `vimls` | Default |

### Formatters & Linters

#### Formatters (`stevearc/conform.nvim`)

Defined in [`formatters/init.lua`](lua/warpcode/plugins/plugin/formatters/init.lua) and [`formatters/servers.lua`](lua/warpcode/plugins/plugin/formatters/servers.lua):

- `lazy = false`, `notify_on_error = false`, `timeout_ms = 5000`, `lsp_format = 'fallback'`.
- `format_on_save` runs automatically unless `vim.g.disable_autoformat` or `vim.b[bufnr].disable_autoformat` is truthy (controlled by [`:FormatToggle`](#custom-user-commands)).
- Overrides `lsp.format` at priority `50` (runs asynchronously with `lsp_format = 'fallback'`).

| Filetype | Formatter(s) | Mason Package |
|---|---|---|
| `_` (fallback) | `prettier` | `prettier` |
| `json` | `fixjson` | `fixjson` |
| `lua` | `stylua` | `stylua` |
| `php` | `php_cs_fixer` | `php-cs-fixer` |
| `python` | `black`, `isort` | `black`, `isort` |

#### Linters (`mfussenegger/nvim-lint`)

Defined in [`linters/init.lua`](lua/warpcode/plugins/plugin/linters/init.lua) and [`linters/servers.lua`](lua/warpcode/plugins/plugin/linters/servers.lua):

- `event = { 'BufReadPre', 'BufNewFile' }`.
- Runs `lint.try_lint(nil, { ignore_errors = true })` on `BufEnter`, `BufWritePost`, `InsertLeave`, and `TextChanged`.

| Filetype | Linter(s) | Mason Installed? | Notes |
|---|---|---|---|
| `json` | `jsonlint` | Yes | |
| `markdown` | `markdownlint` | Yes | |
| `php` | `php`, `phpcs` | `php`: **No** (system); `phpcs`: Yes | `phpcs` args overridden to `-q --standard=PSR12 --report=json -` |
| `python` | `flake8` | Yes | |
| `zsh` | `zsh` | **No** (system) | |

### Treesitter

Defined in [`treesitter.lua`](lua/warpcode/plugins/plugin/treesitter.lua):

| Plugin | Notes |
|---|---|
| `nvim-treesitter/nvim-treesitter` | `build = ':TSUpdate'`, `auto_install = true`, `highlight.enable = true` (`additional_vim_regex_highlighting = { 'ruby' }`), `indent.enable = true` (`disable = { 'ruby' }`) |
| `nvim-treesitter/playground` | AST inspection playground |
| `nvim-treesitter/nvim-treesitter-textobjects` | `select.enable = true` (`lookahead = true`, `@function.outer` linewise `V`), `swap.enable = true`, `move.enable = true` (`set_jumps = true`). All keymaps are currently commented out. |
| `nvim-treesitter/nvim-treesitter-context` | Sticky scope header context |
| `p00f/nvim-ts-rainbow` | Installed; `rainbow` config block is currently commented out |

35 `ensure_installed` parsers: `awk`, `bash`, `c`, `c_sharp`, `cpp`, `css`, `csv`, `dockerfile`, `html`, `javascript`, `jsdoc`, `json`, `json5`, `jsonc`, `lua`, `luadoc`, `make`, `markdown`, `php`, `phpdoc`, `python`, `regex`, `scss`, `sql`, `svelte`, `terraform`, `tmux`, `toml`, `tsx`, `typescript`, `vim`, `vimdoc`, `vue`, `xml`, `yaml`.

### Navigation, Search & File Browser

Defined in [`telescope.lua`](lua/warpcode/plugins/plugin/telescope.lua) and [`file-browser.lua`](lua/warpcode/plugins/plugin/file-browser.lua):

| Plugin | Notes |
|---|---|
| `nvim-telescope/telescope.nvim` | `branch = '0.1.x'`; overrides `buffers.browse` (MRU, normal mode, ignores current buffer), `diagnostics.buffer`/`workspace` (priority `20`), `fs.find_files` (`git_files` with `show_untracked = true`, fallback `find_files` with `hidden = true`), `fs.find_recent_files` (`oldfiles` with `cwd_only = true`), and `search.file_contents` (`live_grep`); also registers `LspAttach` `lsp.definition`/`implementation`/`references`/`type_definition` at priority `10` (ties with `lsp/init.lua` — see [Known Issues](#troubleshooting--known-issues)) |
| `BurntSushi/ripgrep` | Dependency for Telescope `live_grep` |
| `nvim-telescope/telescope-fzf-native.nvim` | `build = 'make'`, conditional on `make` executable; loaded via `pcall` |
| `nvim-telescope/telescope-ui-select.nvim` | Dropdown theme for `vim.ui.select`; loaded via `pcall` |
| `nvim-telescope/telescope-symbols.nvim` | Symbol picker extension |
| `nvim-tree/nvim-tree.lua` | Disables `netrw` (`loaded_netrw = 1`, `loaded_netrwPlugin = 1`), enables `termguicolors`, overrides `fs.file_tree` (`NvimTreeToggle`) and `fs.find_buffer` (`NvimTreeFindFile`) at priority `10` |

*(Note: `telescope.lua` also calls `pcall(telescope.load_extension, 'dap')`, though `telescope-dap.nvim` is commented out in dependencies.)*

### Git / Version Control

Defined in [`version-control.lua`](lua/warpcode/plugins/plugin/version-control.lua):

| Plugin | Notes |
|---|---|
| `tpope/vim-fugitive` | Provides `:Git`; `vcs.show_status` toggles the Fugitive status buffer when `FugitiveHead() ~= ''` |
| `tpope/vim-rhubarb` | GitHub integration for Fugitive (`:GBrowse`) |
| `lewis6991/gitsigns.nvim` | Custom signs (`+`, `┃`, `_`, `‾`, `~`, `┆`); binds 16 buffer-local `vcs.*` actions in `on_attach` using `require('gitsigns')` (safe under lazy loading, commit `34347fe`) |

### Database

Defined in [`db.lua`](lua/warpcode/plugins/plugin/db.lua):

| Plugin | Notes |
|---|---|
| `kristijanhusak/vim-dadbod-ui` | Lazy-loaded on `:DBUI`, `:DBUIToggle`, `:DBUIAddConnection`, `:DBUIFindBuffer`; uses `vim.g.have_nerd_font`; `vim.g.dbs` contains commented placeholder examples |
| `tpope/vim-dadbod` | `lazy = true` |
| `kristijanhusak/vim-dadbod-completion` | `ft = { 'sql', 'mysql', 'plsql' }`, `lazy = true` |

### Debugging & Testing

Defined in [`debug/init.lua`](lua/warpcode/plugins/plugin/debug/init.lua):

| Plugin | Notes |
|---|---|
| `mfussenegger/nvim-dap` | `priority = 10` (loads after Mason/autocomplete setup); binds all 7 `debug.*` actions at priority `10` |
| `rcarriga/nvim-dap-ui` | Left sidebar (size `50`): `scopes` (70%), `breakpoints` (10%), `stacks` (20%); bottom panel (size `10`): `repl` (100%); auto-opens on session start and closes on terminate/exit |
| `nvim-neotest/nvim-nio` | Async I/O dependency for `nvim-dap-ui` |
| `jay-babu/mason-nvim-dap.nvim` | `automatic_setup = true`, `ensure_installed = { 'php' }` |
| `theHamsta/nvim-dap-virtual-text` | Inline variable values during debug sessions |
| `vim-test/vim-test` | Sets `vim.g['test#neovim#start_normal'] = 1` |

Configured PHP Xdebug DAP profiles:
1. `Listen for Martini xdebug` — port `9003`, `log = true`, `pathMappings = { ['/var/www/html/martini-git'] = '${workspaceFolder}' }`
2. `Listen for xdebug` — port `9003`, `log = true`
3. `Launch currently open script` — `program = '${file}'`, `cwd = '${fileDirname}'`, `port = 0`, `XDEBUG_MODE=debug,develop`
4. `Launch Built-in web server` — `php -dxdebug.mode=debug -dxdebug.start_with_request=yes -S localhost:0`, port `9003`, `openExternally`

---

## Keybindings

Leader and localleader are both **`<Space>`**.

### Core & Navigation

From [`lua/warpcode/keymaps.lua`](lua/warpcode/keymaps.lua) (showing active plugin handler where overridden):

| Mode | Key | Action / Description |
|---|---|---|
| `n` | `[b` / `]b` | Previous / next buffer |
| `n` | `<leader>bb` | Browse buffers (Telescope MRU, normal mode; fallback `:buffers`) |
| `n` | `<leader>bq` | Close buffer (opens empty buffer if last listed, then `bd! #`) |
| `n` | `<leader>ft` | Toggle file tree (`NvimTreeToggle`; fallback `:Lexplore`) |
| `n` | `<leader>fb` | Find current buffer in file tree (`NvimTreeFindFile`; fallback `:Lexplore`) |
| `n` | `<leader>ff` | Find files (`git_files` with untracked, fallback `find_files` hidden; raw fallback `:find `) |
| `n` | `<leader>fr` | Find recent files (`oldfiles` scoped to cwd; fallback `:oldfiles`) |
| `n` | `<leader>fg` | Live grep (`telescope.builtin.live_grep`; fallback `:vimgrep`) |
| `n` | `<leader>ss` / `<leader>sg` | Search file contents (`live_grep`; fallback `:vimgrep`) |
| `n` | `<leader>/` | Clear search highlight (`:noh`) |
| `v` | `<leader>p` | Paste without overwriting yank register (`"_dP`) |
| `n`, `v` | `<leader>dd` | Delete without copying (`"_d`) |
| `n` | `<leader>Y` | Copy entire buffer to system clipboard (`gg"+yG<C-o>`) |
| `n` | `Y` | Yank to end of line (`yg_`) |
| `n` | `gV` | Visually select last changed/pasted text (`` `[v`] ``) |
| `n` | `<leader>yp` | Copy relative file path to `+` register |
| `n` | `<leader>yr` | Copy `path:line` reference to `+` register |
| `n` | `]q` / `[q` / `]Q` / `[Q` | Quickfix next / prev / last / first |
| `n` | `<leader>qo` / `<leader>qc` / `<leader>qt` | Quickfix open / close / toggle |
| `n` | `]l` / `[l` / `]L` / `[L` | Loclist next / prev / last / first |
| `n` | `<leader>lo` / `<leader>lc` / `<leader>lt` | Loclist open / close / toggle |
| `n`, `v` | `;` | Enter command mode (`:`) |
| `v` | `<` / `>` | Re-indent while preserving visual selection |
| `i` | `jk` / `kj` | Exit insert mode (`<ESC>`) |
| `i` | `,` / `.` / `!` / `?` | Insert-mode undo breakpoints (`<c-g>u`) |
| `n` | `j` / `k` | Move by visual line (`gj` / `gk`) |
| *(all)* | `<A-h>` / `<A-j>` / `<A-k>` / `<A-l>` / `<A-w>` | Window navigation (`<C-w>h/j/k/l/w`) |
| `n`, `v`, `i` | `<c-j> :m` / `<c-k> :m` | *Intended line-move bindings; malformed LHS — see [Known Issues](#troubleshooting--known-issues)* |

### LSP, Diagnostics & Formatting

| Mode | Key | Action / Description |
|---|---|---|
| `n` | `[d` / `]d` | Previous / next diagnostic |
| `n` | `<leader>db` | Buffer diagnostics (Telescope; fallback `setloclist`) |
| `n` | `<leader>dw` | Workspace diagnostics (Telescope; fallback `setqflist`) |
| `n`, `v` | `<leader>ca` | Code action (`Lspsaga code_action`, prio `15`; fallback `vim.lsp.buf.code_action`) |
| `n` | `<leader>rn` | Rename symbol (`Lspsaga rename`, prio `15`; fallback `vim.lsp.buf.rename`) |
| `n`, `x` | `<leader>=` | Format (`conform.nvim` async w/ LSP fallback, prio `50`; fallback `vim.lsp.buf.format`) |
| `n` | `gd` | Go to definition (`vim.lsp.buf.definition` / Telescope `lsp_definitions`, prio `10` tie) |
| `n` | `gD` | Go to declaration (`vim.lsp.buf.declaration`) |
| `n` | `gi` | Go to implementation (`vim.lsp.buf.implementation` / Telescope `lsp_implementations`, prio `10` tie) |
| `n` | `gr` | Go to references (`vim.lsp.buf.references` / Telescope `lsp_references`, prio `10` tie) |
| `n` | `<leader>D` | Go to type definition (`vim.lsp.buf.type_definition` / Telescope `lsp_type_definitions`, prio `10` tie) |
| `n` | `K` | Hover documentation (`vim.lsp.buf.hover`) |
| `n` | `<C-k>` | Signature help (`vim.lsp.buf.signature_help`) |
| `n` | `<leader>wa` / `<leader>wr` / `<leader>wl` | Add / remove / list workspace folders |

### AI & Copilot Mappings

From [`keymaps.lua`](lua/warpcode/keymaps.lua) and [`ai.lua`](lua/warpcode/plugins/plugin/ai.lua):

| Mode | Key | Action / Description |
|---|---|---|
| `i` | `<C-s>[` / `<C-s>]` | Previous / next Copilot suggestion (`ai.previous` / `ai.next`) |
| `i` | `<C-s>s` | Request Copilot suggestions (`ai.suggest`) |
| `i` | `<C-s>a` | Accept Copilot suggestion (`ai.accept`) |
| `i` | `<C-s>l` | Accept one line of suggestion (`ai.accept_line`) |
| `i` | `<leader>sa` / `[[` / `]]` / `<C-h>` / `<C-;>` | Direct `<Plug>(copilot-suggest/previous/next/dismiss/accept-line)` mappings *(note conflicts in [Known Issues](#troubleshooting--known-issues))* |
| `n` | `<leader>ai>` | *Unimplemented placeholder mapping with trailing `>` typo* |
| `n` | `<leader>ai` | CopilotChat: Ask input prompt |
| `n` | `<leader>aq` | CopilotChat: Quick chat on current buffer (`:CopilotChatBuffer`) |
| `n` | `<leader>av` | CopilotChat: Toggle chat split (`:CopilotChatToggle`) |
| `x` | `<leader>av` | CopilotChat: Visual chat (`:CopilotChatVisual`, missing `<cr>`) |
| `x` | `<leader>ax` | CopilotChat: Inline floating chat (`:CopilotChatInline`) |
| `n` | `<leader>ah` / `<leader>ap` | CopilotChat: Select prompt (`select_prompt()`) |
| `x` | `<leader>ap` | CopilotChat: Visual prompt picker *(uses legacy `CopilotChat.integrations.telescope` — see [Known Issues](#troubleshooting--known-issues))* |
| `n` | `<leader>ae` | CopilotChat: Explain code (`:CopilotChatExplain`) |
| `n` | `<leader>at` | CopilotChat: Generate tests (`:CopilotChatTests`) |
| `n` | `<leader>ar` / `<leader>aR` | CopilotChat: Review / refactor code |
| `n` | `<leader>an` | CopilotChat: Better naming (`:CopilotChatBetterNamings`) |
| `n` | `<leader>am` / `<leader>aM` | CopilotChat: Commit message (all / staged changes) |
| `n` | `<leader>af` | CopilotChat: Fix diagnostic (`:CopilotChatFixDiagnostic`) |
| `n` | `<leader>ad` | CopilotChat: Debug info (`:CopilotChatDebugInfo`) |
| `n` | `<leader>al` | CopilotChat: Reset buffer & chat history (`:CopilotChatReset`) |
| `n` | `<leader>a?` | CopilotChat: Select models (`:CopilotChatModels`) |

Inside the `CopilotChat` window: `q` / `<C-c>` close, `<C-x>` reset, `<CR>` / `<C-CR>` submit, `<C-y>` accept diff, `<Tab>` complete (`@`/`/`), `gmy` yank diff, `gmd` show diff, `gmp` show prompt info, `gms` show context, `gmh` show help.

### Version Control (Git)

From [`keymaps.lua`](lua/warpcode/keymaps.lua) and [`version-control.lua`](lua/warpcode/plugins/plugin/version-control.lua):

| Mode | Key | Action / Description |
|---|---|---|
| `n` | `<leader>vl` | Toggle Fugitive `:Git` status buffer |
| `n` | `[C` / `[c` / `]c` / `]C` | First / previous / next / last hunk |
| `n` / `v` | `<leader>vs` | Stage hunk / selected lines |
| `n` / `v` | `<leader>vr` | Reset hunk / selected lines |
| `n` | `<leader>vu` | Undo stage hunk |
| `n` | `<leader>vp` | Preview hunk |
| `n` | `<leader>vS` / `<leader>vR` | Stage / reset entire buffer |
| `n` | `<leader>vb` | Toggle current-line blame *(overwrites `vcs.hunk_blame` — see [Known Issues](#troubleshooting--known-issues))* |
| `n` | `<leader>vd` / `<leader>vD` | Diff working tree / diff `HEAD` (`diffthis('~')`) |
| `n` | `<leader>vt` | Toggle show deleted lines |

### Debugging

From [`keymaps.lua`](lua/warpcode/keymaps.lua) and [`debug/init.lua`](lua/warpcode/plugins/plugin/debug/init.lua):

| Mode | Key | Action / Description |
|---|---|---|
| `n` | `<leader>dt` | Toggle breakpoint |
| `n` | `<leader>dT` | Conditional breakpoint (prompts for condition) |
| `n` | `<leader>dc` / `<leader>dC` | Continue / terminate |
| `n` | `<leader>do` / `<leader>di` / `<leader>dI` | Step over / step into / step out |

### Autocompletion, Snippets & Telescope

| Context | Mode | Key | Action |
|---|---|---|---|
| `nvim-cmp` | `i` | `<C-n>` / `<C-p>` | Next / previous completion item |
| `nvim-cmp` | `i` | `<C-b>` / `<C-f>` | Scroll docs up / down (`-4` / `+4`) |
| `nvim-cmp` | `i` | `<C-y>` | Confirm selection (`select = true`) |
| `nvim-cmp` | `i`, `c` | `<C-e>` | Abort / close completion menu |
| `nvim-cmp` | `i` | `<C-Space>` | Manually trigger completion |
| `LuaSnip` | `i`, `s` | `<C-l>` / `<C-h>` | Expand or jump forward / jump backward |
| Telescope | `i` | `<C-h>` / `<ESC>` | Open `which_key` / close picker |
| Telescope buffers | `n` | `<C-d>` | Force-delete selected buffer |

### Filetype-Local & Optional Module Mappings

| Source | Mode | Key | Action |
|---|---|---|---|
| [`after/ftplugin/netrw.vim`](after/ftplugin/netrw.vim) | `n` | `<c-a>` | Open entry and switch window (`<cr>:wincmd W<cr>`) |
| [`after/ftplugin/vim.vim`](after/ftplugin/vim.vim) | `n` | `<leader><CR>` | Source current Vimscript file (`:so %<CR>`) |
| [`lua/warpcode/utils/terminal.lua`](lua/warpcode/utils/terminal.lua) *(inactive unless required)* | `n`, `t` | `<leader>tt` | Toggle 80% centered rounded floating terminal |
| [`lua/warpcode/utils/terminal.lua`](lua/warpcode/utils/terminal.lua) *(inactive unless required)* | `t` | `<esc><esc>` | Exit terminal mode (`<c-\><c-n>`) |

### Command-Line Abbreviations

Defined in [`lua/warpcode/keymaps.lua`](lua/warpcode/keymaps.lua) via `cnoreabbrev`:
`W!` → `w!`, `Q!` → `q!`, `Qall!` → `qall!`, `Wq` / `wQ` / `WQ` → `wq`, `Wa` → `wa`, `W` → `w`, `Q` → `q`, `Qa` → `qa`, `Qall` → `qall`.

---

## Custom User Commands

| Command | Defined In | Behavior |
|---|---|---|
| `:FormatToggle` | [`lua/warpcode/plugins/plugin/formatters/init.lua`](lua/warpcode/plugins/plugin/formatters/init.lua) | Toggles global `vim.g.disable_autoformat` for `conform.nvim` format-on-save and emits an `INFO` notification |
| `:FormatToggle!` | [`lua/warpcode/plugins/plugin/formatters/init.lua`](lua/warpcode/plugins/plugin/formatters/init.lua) | Toggles buffer-local `vim.b.disable_autoformat` (takes precedence over global flag) and emits an `INFO` notification |
| `:CopilotChatVisual [args]` | [`lua/warpcode/plugins/plugin/ai.lua`](lua/warpcode/plugins/plugin/ai.lua) | Range command; asks CopilotChat with the visual selection |
| `:CopilotChatInline [args]` | [`lua/warpcode/plugins/plugin/ai.lua`](lua/warpcode/plugins/plugin/ai.lua) | Range command; opens a cursor-relative floating chat window (`width = 1`, `height = 0.4`, `row = 1`) for the visual selection |
| `:CopilotChatBuffer [args]` | [`lua/warpcode/plugins/plugin/ai.lua`](lua/warpcode/plugins/plugin/ai.lua) | Range command; asks CopilotChat with the current buffer as selection |

Common plugin-provided commands: `:Lazy`, `:Mason`, `:MasonToolsInstallSync`, `:TSUpdate`, `:TSInstallSync`, `:NvimTreeToggle`, `:NvimTreeFindFile`, `:Git`, `:Lspsaga`, `:DBUI`, `:DBUIToggle`, `:DBUIAddConnection`, `:DBUIFindBuffer`, `:checkhealth warpcode`, `:PlenaryBustedDirectory`.

---

## Autocommands

| Augroup | Events | Pattern / Scope | Behavior | Source |
|---|---|---|---|---|
| `warpcode-highlight-yank` | `TextYankPost` | Global | Calls `vim.highlight.on_yank()` | [`autocommands/init.lua`](lua/warpcode/autocommands/init.lua) |
| `warpcode-line-numbers` | `BufEnter`, `FocusGained`, `InsertLeave` | Global | Enables `number = true`, `relativenumber = true` (sets `number = false` on non-modifiable buffers) | [`autocommands/init.lua`](lua/warpcode/autocommands/init.lua) |
| `warpcode-line-numbers` | `BufLeave`, `FocusLost`, `InsertEnter` | Global | Disables `relativenumber` (keeps `number = true` on modifiable buffers) | [`autocommands/init.lua`](lua/warpcode/autocommands/init.lua) |
| `warpcode-lsp-attach` | `LspAttach` | Buffer | Registers default `vim.lsp.buf.*` actions at priority `10`; if `client.server_capabilities.documentHighlightProvider` is truthy, attaches `CursorHold`/`CursorHoldI` highlighting and `CursorMoved`/`CursorMovedI` clearing | [`lsp/init.lua`](lua/warpcode/plugins/plugin/lsp/init.lua) |
| `warpcode-lsp-attach-lsp-saga` | `LspAttach` | Buffer | Overrides `lsp.code_action` and `lsp.rename` with `Lspsaga` at priority `15` | [`lsp/init.lua`](lua/warpcode/plugins/plugin/lsp/init.lua) |
| `warpcode-lsp-attach-telescope` | `LspAttach` | Buffer | Registers Telescope `lsp.definition`, `lsp.implementation`, `lsp.references`, and `lsp.type_definition` at priority `10` (same priority as `warpcode-lsp-attach`; distinct `event.id` values append rather than replace) | [`telescope.lua`](lua/warpcode/plugins/plugin/telescope.lua) |
| `warpcode-lint` | `BufEnter`, `BufWritePost`, `InsertLeave`, `TextChanged` | Global | Calls `require('lint').try_lint(nil, { ignore_errors = true })` | [`linters/init.lua`](lua/warpcode/plugins/plugin/linters/init.lua) |
| `warpcode-workkspace-folder` *(typo)* | `BufEnter` | Global | Sets `vim.b.workspace_folder` to parent dir of nearest `.git` starting from `getcwd()` | [`ai.lua`](lua/warpcode/plugins/plugin/ai.lua) |
| *(ungrouped)* | `BufEnter` | `copilot-*` | Enables local `number` and `relativenumber` | [`ai.lua`](lua/warpcode/plugins/plugin/ai.lua) |

---

## Snippets

- External packs loaded via `LuaSnip` in [`autocomplete/init.lua`](lua/warpcode/plugins/plugin/autocomplete/init.lua): `rafamadriz/friendly-snippets` (VS Code format), `honza/vim-snippets` (SnipMate format), and `luasnip.loaders.from_lua.lazy_load()` (no Lua snippet files are currently committed).
- Local files under `snippets/`:
  - [`snippets/all/file.json`](snippets/all/file.json): `filename` (`${TM_FILENAME}`), `filepath` (`${RELATIVE_FILEPATH}`)
  - [`snippets/martini-html.json`](snippets/martini-html.json): `if`, `ife`, `ifi`, `ifei`, `section`, `escape`, `escapejs`, `raw`
  - [`snippets/martini-php.json`](snippets/martini-php.json): `martini` (`\Factory::getMartini()`), `martinidb` (`\Factory::getMartiniDb()`)
  - [`snippets/martini-php.snippets`](snippets/martini-php.snippets): `class_module` (SnipMate-style PHP `\ModuleController` template using VS Code variables)
- [`package.json`](package.json) declares `contributes.snippets` for `all`, `martini-html`, `martini-php`, `php` (`./snippets/php.json` — missing), and `shellscript`/`shell`/`sh`/`zsh` (`./snippets/shell.json` — missing).

---

## Formatting, Linting & Repo Config

- **StyLua** ([`.stylua.toml`](.stylua.toml)): `column_width = 120`, `line_endings = "Unix"`, `indent_type = "Spaces"`, `indent_width = 2`, `quote_style = "AutoPreferSingle"`, `call_parentheses = "Always"`, `collapse_simple_statement = "Never"`, `[sort_requires] enabled = false`.
- **LuaLS** ([`.luarc.json`](.luarc.json)): `Lua.workspace.checkThirdParty = false`, `diagnostics.globals = ["vim"]`.
- **Git ignore** ([`.gitignore`](.gitignore)): swap/undo files (`*.swp`, `*.un~`, `backup/`, `swap/`, `undo/`), `.netrwhist`, `.php-cs-fixer.cache`, `node_modules/`, `php_modules/`, `.npm`, `package-lock.json`, `composer.lock`, and `.env*` files.
- **Docker ignore** ([`.dockerignore`](.dockerignore)): `.git`, `.github`.
- **Issue templates**: [`.github/ISSUE_TEMPLATE/bug_report.md`](.github/ISSUE_TEMPLATE/bug_report.md) (`[BUG]`), [`.github/ISSUE_TEMPLATE/feature_request.md`](.github/ISSUE_TEMPLATE/feature_request.md) (`[FEATURE]`).

---

## Health Check, Testing & CI

### Native Health Check

Run inside Neovim:

```vim
:checkhealth warpcode
```

[`lua/warpcode/health.lua`](lua/warpcode/health.lua) checks:
1. Neovim version (`>= 0.9.0`; note LSP `vim.lsp.config` requires `0.11+`).
2. External executables in `PATH`: `git`, `rg`, `fd`, `lazygit` (warns if missing).
3. Loading of 6 core modules: `warpcode.utils.terminal`, `warpcode.utils.commands`, `warpcode.utils.priority-queue`, `warpcode.utils.keymap-actions`, `warpcode.settings`, `warpcode.keymaps`.

### Unit Tests

Run via Make (requires `plenary.nvim` installed in Neovim's runtimepath):

```bash
make test
```

Equivalent direct command: `nvim --headless -c "PlenaryBustedDirectory tests/"`.

| Spec File | Coverage |
|---|---|
| [`tests/warpcode/health_spec.lua`](tests/warpcode/health_spec.lua) | Version check, missing-tool warnings, module load success/errors |
| [`tests/warpcode/keymaps_spec.lua`](tests/warpcode/keymaps_spec.lua) | `<leader>qt` quickfix toggle and `<leader>lt` loclist toggle |
| [`tests/warpcode/settings_spec.lua`](tests/warpcode/settings_spec.lua) | Leaders, backup, clipboard, splits, search, undo, diagnostic formatter |
| [`tests/warpcode/terminal_spec.lua`](tests/warpcode/terminal_spec.lua) | `create_floating_window` and `toggle_terminal` buffer/window lifecycle |
| [`tests/warpcode/plugins/bootstrap_spec.lua`](tests/warpcode/plugins/bootstrap_spec.lua) | `lazy.nvim` clone failure echo and `os.exit(1)` |
| [`tests/warpcode/plugins/lsp_spec.lua`](tests/warpcode/plugins/lsp_spec.lua) | `LspAttach` handles nil `client.server_capabilities` safely (PR #75) |
| [`tests/warpcode/plugins/plugin/formatters/init_spec.lua`](tests/warpcode/plugins/plugin/formatters/init_spec.lua) | `format_on_save` global/buffer flags and buffer-local precedence (PR #79) |
| [`tests/warpcode/utils/commands_spec.lua`](tests/warpcode/utils/commands_spec.lua) | `M.run`, `M.complete`, `M.register`, `M.deregister`, escaped spaces, empty args |
| [`tests/warpcode/utils/keymap-actions_spec.lua`](tests/warpcode/utils/keymap-actions_spec.lua) | Unimplemented warnings, execution/args, non-function entries, priority, buffer override, `uniqid` updates |
| [`tests/warpcode/utils/priority-queue_spec.lua`](tests/warpcode/utils/priority-queue_spec.lua) | Queue creation, dead-buffer filtering, per-pass `nvim_buf_is_loaded` caching, `getItems`/`getFirstItem` |

### Continuous Integration

[`.github/workflows/build_and_test.yml`](.github/workflows/build_and_test.yml) triggers on `push` and `pull_request` to `master`, plus manual `workflow_dispatch`:
- Uses `ubuntu-latest`, `actions/checkout@v2`, `actions/setup-node@v2` (`node-version: '16'`), `actions/setup-python@v2` (`python-version: '3.x'`).
- Installs Neovim nightly via `ppa:neovim-ppa/unstable` and apt packages (`gcc`, `g++`, `git`, `lua5.3`, `make`, `unzip`, `xclip`, `xfonts-utils`, `zsh`).
- Runs `make install`. *(Does not install `php` and does not run `make test`.)*

---

## Troubleshooting & Known Issues

### Common Checks

- **Verify installed tools**: run `:checkhealth warpcode`, plus `nvim --version`, `git --version`, `node --version`, `rg --version`, `php --version`, `gh --version`.
- **No Nerd Font icons**: set `vim.g.have_nerd_font = false` in [`lua/warpcode/settings.lua`](lua/warpcode/settings.lua).
- **LSP fails with `attempt to call field 'config' (a nil value)`**: upgrade to Neovim 0.11+ (required by `vim.lsp.config` in [`lsp/init.lua`](lua/warpcode/plugins/plugin/lsp/init.lua)).
- **Missing `ripgrep`**: Telescope `live_grep` requires `rg` in `PATH`.
- **`make` fails with unsupported architecture**: use the [manual symlink workflow](#manual-symlink-non-destructive) on Linux `arm64`, Intel macOS, or distros where `uname -p` outputs `unknown`.
- **Disable autoformat temporarily**: run `:FormatToggle` (global) or `:FormatToggle!` (current buffer).

### Known Code / Config Discrepancies

The following pre-existing issues exist in the codebase (documented here as-is without modifying non-Markdown files):

1. **Neovim version mismatch**: `health.lua:24` checks `nvim-0.9.0`, while `lsp/init.lua:142,148` requires Neovim 0.11+'s `vim.lsp.config`.
2. **Missing `php` in Docker & CI**: `Makefile:3` requires `php` in `PATH`, but neither `Dockerfile` nor `.github/workflows/build_and_test.yml` installs it. CI also uses deprecated `v2` actions / Node 16 and does not execute `make test`.
3. **Destructive `make link` / `make install`**: `Makefile:43-49` runs `clean`, deleting `~/.cache/nvim`, `~/.config/nvim`, and `~/.local/share/nvim`.
4. **Keymap bugs**:
   - `lua/warpcode/keymaps.lua:20`: `'<leader>ai>'` has a trailing `>` typo and no `ai.chat` implementation.
   - `lua/warpcode/keymaps.lua:174-179`: LHS strings include `' :m'` / `' <esc>:m'` instead of `'<c-j>'` / `'<c-k>'`.
   - `lua/warpcode/keymaps.lua:213,216`: `<leader>vb` is mapped twice; `vcs.toggle_blame_line` overwrites `vcs.hunk_blame`.
   - `lua/warpcode/plugins/plugin/ai.lua:58-62`: insert-mode `<leader>sa`, `[[`, `]]`, and `<C-h>` conflict with normal typing and `nvim-cmp`'s LuaSnip `<C-h>` jump-back.
   - `lua/warpcode/plugins/plugin/ai.lua:236,249`: visual `<leader>ap` calls `CopilotChat.integrations.telescope` / `CopilotChat.actions`, and visual `<leader>av` omits `<cr>`.
   - `lua/warpcode/plugins/plugin/lsp/init.lua:102-117` & `lua/warpcode/plugins/plugin/telescope.lua:156-164`: both register `lsp.definition`, `lsp.implementation`, `lsp.references`, and `lsp.type_definition` on `LspAttach` at priority `10` with distinct autocmd `event.id` values (`PQueue:add` appends instead of replacing), and `lua/warpcode/utils/priority-queue.lua:63-67` sorts with strict `>` without a deterministic tie-breaker.
5. **Unwired / inactive modules**:
   - `lua/warpcode/utils/terminal.lua` is not required at startup (only referenced in `health.lua:4`), so `<leader>tt` and terminal `<esc><esc>` are inactive until manually required.
   - `lua/warpcode/utils/commands.lua` is unused outside its unit test.
   - `lua/warpcode/plugins/plugin/autocomplete/sources/{gh_issues,spell}.lua` are commented out in `autocomplete/init.lua:230-231`.
   - `nvimtools/none-ls.nvim` is installed without calling `setup()`.
   - `telescope.lua:64` calls `pcall(telescope.load_extension, 'dap')` while `telescope-dap.nvim` is commented out.
6. **Snippet manifest & loader gaps**: `package.json:30,39` reference missing `./snippets/php.json` and `./snippets/shell.json`; local files under `snippets/` are not passed via `paths` to LuaSnip's VS Code/SnipMate loaders; `snippets/martini-php.json:14` has a copy-pasted description on `martinidb`.
7. **Minor bugs & deprecations**:
   - `lua/warpcode/autocommands/init.lua:14`: uses deprecated `vim.api.nvim_buf_get_option`.
   - `lua/warpcode/plugins/setup.lua:53`: highlight typo `WinSeperator` (instead of `WinSeparator`).
   - `lua/warpcode/plugins/plugin/ai.lua:64,69`: augroup typo `warpcode-workkspace-folder` and unused `require('lspconfig.util')`.
   - `lua/warpcode/utils/keymap-actions.lua:12`: notification typo `"is not imlemented"`.
   - `lua/warpcode/plugins/plugin/autocomplete/init.lua:190-199`: `menu_symbols` omits `emoji` and `cmdline` (both fall back to `[<name>]`).
