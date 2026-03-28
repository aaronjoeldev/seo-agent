---
name: obsidian
description: |
  Work with Obsidian vaults (plain Markdown notes) and automate via obsidian-cli.

  Triggers when user mentions:
  - "Obsidian vault"
  - "search notes" or "create note" (in context of Obsidian)
  - "wikilinks" or "[[wiki links]]"
  - "obsidian-cli"
metadata:
  openclaw:
    emoji: "💎"
    requires:
      bins: ["obsidian-cli"]
    install:
      - id: brew
        kind: brew
        formula: yakitrak/yakitrak/obsidian-cli
        bins: ["obsidian-cli"]
        label: Install obsidian-cli (brew)
---

# Obsidian

Obsidian vault = a normal folder on disk.

## Vault Structure (Typical)

- **Notes:** `*.md` (plain text Markdown; edit with any editor)
- **Config:** `.obsidian/` (workspace + plugin settings; usually don't touch from scripts)
- **Canvases:** `*.canvas` (JSON)
- **Attachments:** whatever folder you chose in Obsidian settings (images/PDFs/etc.)

## Find the Active Vault(s)

Obsidian desktop tracks vaults here (source of truth):

- `~/Library/Application Support/obsidian/obsidian.json`

`obsidian-cli` resolves vaults from that file; vault name is typically the **folder name** (path suffix).

### Fast "what vault is active / where are the notes?"

- If you've already set a default: `obsidian-cli print-default --path-only`
- Otherwise, read `~/Library/Application Support/obsidian/obsidian.json` and use the vault entry with `"open": true`.

> **Notes:**
> - Multiple vaults common (iCloud vs `~/Documents`, work/personal, etc.). Don't guess; read config.
> - Avoid writing hardcoded vault paths into scripts; prefer reading the config or using `print-default`.

## Quick Usage (Already Configured)

### Set a default vault (once)

```bash
obsidian-cli set-default "<vault-folder-name>"
obsidian-cli print-default
obsidian-cli print-default --path-only
```

### Search notes

```bash
# Search note names
obsidian-cli search "query"

# Search inside notes (shows snippets + lines)
obsidian-cli search-content "query"
```

### Create a note

```bash
obsidian-cli create "Folder/New note" --content "..." --open
```

> Requires Obsidian URI handler (`obsidian://…`) working (Obsidian installed).
> Avoid creating notes under "hidden" dot-folders (e.g. `.something/...`) via URI; Obsidian may refuse.

### Move/rename (safe refactor)

```bash
obsidian-cli move "old/path/note" "new/path/note"
```

Updates `[[wikilinks]]` and common Markdown links across the vault (this is the main win vs `mv`).

### Delete a note

```bash
obsidian-cli delete "path/note"
```

### Direct edits

Prefer direct edits when appropriate: open the `.md` file and change it; Obsidian will pick it up.

## First-Time Setup (If Not Configured)

1. **Install obsidian-cli:**
   ```bash
   brew install yakitrak/yakitrak/obsidian-cli
   ```

2. **Verify Obsidian is installed** and has at least one vault opened.

3. **Set a default vault:**
   ```bash
   obsidian-cli set-default "<vault-folder-name>"
   ```

4. **Test it works:**
   ```bash
   obsidian-cli print-default --path-only
   ```

## Common Gotchas

- **Multiple vaults:** Always check which vault is default or read the obsidian.json config.
- **URI handler:** Creating notes via `obsidian-cli create` requires the `obsidian://` URI scheme to be registered.
- **Hidden folders:** Don't try to create notes under dot-folders via the URI handler.
- **Direct file edits:** You can always just edit `.md` files directly; Obsidian syncs automatically.

## Reference

- [Obsidian Help](https://help.obsidian.md)
- [obsidian-cli GitHub](https://github.com/yakitrak/obsidian-cli)
