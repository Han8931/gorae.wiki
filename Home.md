# Gorae Wiki

Welcome to **Gorae** (고래) 🐋 — a cozy **Vim-inspired TUI librarian** for your PDF collection.
This wiki covers setup, configuration, themes, and the everyday workflow.

## Contents

* [[Quick start](https://github.com/Han8931/gorae/wiki/_new#quick-start)](#quick-start)
* [[Configuration](https://github.com/Han8931/gorae/wiki/_new#configuration)](#configuration)

  * [[Config file location](https://github.com/Han8931/gorae/wiki/_new#config-file-location)](#config-file-location)
  * [[Key settings](https://github.com/Han8931/gorae/wiki/_new#key-settings)](#key-settings)
  * [[Helper folders](https://github.com/Han8931/gorae/wiki/_new#helper-folders)](#helper-folders)
* [[Themes](https://github.com/Han8931/gorae/wiki/_new#themes)](#themes)

  * [[Theme file path](https://github.com/Han8931/gorae/wiki/_new#theme-file-path)](#theme-file-path)
  * [[Theme structure](https://github.com/Han8931/gorae/wiki/_new#theme-structure)](#theme-structure)
  * [[Reloading themes](https://github.com/Han8931/gorae/wiki/_new#reloading-themes)](#reloading-themes)
* [[File browsing](https://github.com/Han8931/gorae/wiki/_new#file-browsing)](#file-browsing)

  * [[Navigation](https://github.com/Han8931/gorae/wiki/_new#navigation)](#navigation)
  * [[Selection](https://github.com/Han8931/gorae/wiki/_new#selection)](#selection)
  * [[Sorting](https://github.com/Han8931/gorae/wiki/_new#sorting)](#sorting)
* [[Metadata and notes](https://github.com/Han8931/gorae/wiki/_new#metadata-and-notes)](#metadata-and-notes)
* [[BibTeX](https://github.com/Han8931/gorae/wiki/_new#bibtex)](#bibtex)
* [[arXiv metadata](https://github.com/Han8931/gorae/wiki/_new#arxiv-metadata)](#arxiv-metadata)
* [[Favorites, To-read, reading states](https://github.com/Han8931/gorae/wiki/_new#favorites-to-read-reading-states)](#favorites-to-read-reading-states)
* [[Search and filters](https://github.com/Han8931/gorae/wiki/_new#search-and-filters)](#search-and-filters)
* [[Command palette and help](https://github.com/Han8931/gorae/wiki/_new#command-palette-and-help)](#command-palette-and-help)
* [[Tips](https://github.com/Han8931/gorae/wiki/_new#tips)](#tips)

---

## Quick start

* Launch Gorae and point it at your PDF library (`watch_dir`).
* Browse like Vim/ranger/lf: **`j/k`** to move, **`h/l`** to navigate directories.
* Open command mode with **`:`**, search with **`/`**.
* Mark papers as **Favorite** (`f`) or **To-read** (`t`), and track your progress with **Reading state** (`r`).

---

## Configuration

### Config file location

On first launch, Gorae creates:

* `~/.config/gorae/config.json`
  or `${XDG_CONFIG_HOME}/gorae/config.json` if `XDG_CONFIG_HOME` is set.

Edit config inside the app:

* `:config` — open config using your configured editor

### Key settings

Common keys you'll likely set:

* `watch_dir` — root folder Gorae watches (your PDF library)
* `meta_dir` — metadata storage (SQLite DB)
* `editor` — editor command (e.g., `nvim`)
* `pdf_viewer` — viewer command (e.g., `zathura`)
* `notes_dir` — Markdown notes location
* `theme_path` — path to your active theme file


### Helper folders

Gorae can maintain helper folders inside your library so you can browse curated subsets from **any file manager** (not only inside Gorae):

* `Favorites/`
* `To Read/`
* `Recently Added/`
* `Recently Read/`

---

## Themes

### Theme file path

Default theme path:

* `~/.config/gorae/theme.toml`

Start from a built-in theme:

```sh
cp themes/fancy-dark.toml ~/.config/gorae/theme.toml
```

### Theme structure

Theme TOML is organized like this:

* `[palette]` — base colors
* `[icons]` — glyphs (favorite/to-read/read states, etc.)
* `[components.*]` — per-component styling (headers, lists, preview, status bar, …)

Supported style keys:

* `fg`, `bg`, `bold`, `italic`, `faint`

Palette references are supported:

```toml
fg = "palette.accent"
bg = "palette.bg"
```

Common palette keys:

`bg`, `fg`, `muted`, `accent`, `success`, `warning`, `danger`, `selection`

### Reloading themes

* `:theme show` — show active theme path
* `:theme reload` — reload without restarting (or restart Gorae)

---

## File browsing

Gorae's browsing is inspired by tools like `lf` and `ranger`, with Vim-style movement.

### Navigation

| Key         | Action                   |
| ----------- | ------------------------ |
| `j` / `k`   | Move down / up           |
| `l`         | Enter directory          |
| `h`         | Go to parent directory   |
| `g`         | Go to top                |
| `G`         | Go to bottom             |
| `a`         | Create directory         |
| `R`         | Rename directory         |
| `D`         | Delete file or directory |
| `q` / `Esc` | Quit                     |

> Arrow keys are also supported.

### Selection

| Key     | Action                                                 |
| ------- | ------------------------------------------------------ |
| `Space` | Toggle selection (current item)                        |
| `v`     | Toggle selection for all PDFs (select all / clear all) |

### Sorting

| Key  | Action        |
| ---- | ------------- |
| `sy` | Sort by year  |
| `st` | Sort by title |

---

## Metadata and notes

### Metadata

* `e` — open metadata editor for current PDF
  Inside the editor:

  * `e` — edit inline
  * `v` — open in external editor (`editor` setting)
  * `n` — edit the Markdown note for the current PDF (`notes_dir`)

---

## BibTeX

* `y` — copy BibTeX for the current file (cursor item)

---

## arXiv metadata

Fetch arXiv metadata via command mode:

* `:arxiv <id> [files...]`

Batch apply:

* Select multiple files, then run:

  * `:arxiv -v` — apply to selected files

> Currently, **arXiv is the only supported source** for automatic metadata and BibTeX fetching.

---

## Favorites, To-read, reading states

### Flags

| Key | Action                       |
| --- | ---------------------------- |
| `f` | Toggle Favorite              |
| `t` | Toggle To-read               |
| `u` | Clear flags (opens a prompt) |

### Reading state

* `r` — cycle reading state:

**Unread → Reading → Read**

---

## Search and filters

### Search

* `/` — open search. e.g., `/neural network`

### Filters (flags)

* `-t <title>`
* `-y <year>`
* `-a <author>`
* `-c <content>`: this is the default setting. 

### Results view

| Key         | Action               |
| ----------- | -------------------- |
| `j/k`       | Move                 |
| `Enter`     | Open selected result |
| `Esc` / `q` | Exit results         |

### Quick filters

| Key | Action                          |
| --- | ------------------------------- |
| `F` | Show favorites                  |
| `T` | Show to-read                    |

---

## Command palette and help

* Status bar shows: mode, current directory, selection summary, last message
* `:` — command mode
* `:help` — list available commands

---

## Tips

* Use helper folders (`Favorites/`, `To Read/`, `Recently Added/`, `Recently Read/`) in your desktop file manager to browse curated subsets outside Gorae.

---

If you run into issues or have feature ideas, please open a GitHub issue — we'd love to hear from fellow readers. 🐋