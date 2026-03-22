# Knowledge base setup guide

How my personal knowledge base is set up, synced, and used across projects.

---

## Architecture

**Obsidian vault** *(where I write and edit)* → **GitHub repo** *(where I publish)* → **project CLAUDE.md files** *(where I reference)*

- **Obsidian** is the single source of truth. I edit everything here. Obsidian Sync keeps it on all my devices.
- **GitHub** is the published version. Public repo so raw file URLs work without authentication.
- **Portable CLAUDE.md** is the condensed version I drop into any project repo. It has the essentials baked in and links to the full docs on GitHub.

## Repo details

- **GitHub repo:** https://github.com/brooket-brooket/knowledge-base
- **Local path:** `/Users/bthompson/Brooke's AI Workspace`
- **Branch:** `main`
- **Visibility:** Public

## Folder structure

```
knowledge-base/
├── .gitignore              ← excludes .obsidian/ and .DS_Store
├── CLAUDE.md               ← full project instructions for this workspace
├── portable-claude-md.md   ← condensed version to copy into project repos
└── docs/
    ├── voice-profile-brooke-thompson.md
    ├── how-to-work-with-brooke.md
    └── ai-knowledge-base-roadmap.md
```

## Syncing changes

After editing any file in Obsidian, run `kb-sync` from anywhere in terminal. It adds, commits with today's date, and pushes in one step.

The `kb-sync` function lives in `~/.zshrc`:

```bash
kb-sync() {
  cd "/Users/bthompson/Brooke's AI Workspace" &&
  git add . &&
  git commit -m "Update knowledge base — $(date +%Y-%m-%d)" &&
  git push &&
  cd -
}
```

After any changes to `~/.zshrc`, reload with `source ~/.zshrc`.

## Using in a project

1. Copy `portable-claude-md.md` into the project repo
2. Rename it to `CLAUDE.md`
3. That's it — the essentials are inline, and the full docs are linked via raw GitHub URLs

The raw URLs that the portable file references:

- **Voice profile:** https://raw.githubusercontent.com/brooket-brooket/knowledge-base/main/docs/voice-profile-brooke-thompson.md
- **How to work with me:** https://raw.githubusercontent.com/brooket-brooket/knowledge-base/main/docs/how-to-work-with-brooke.md
- **Knowledge base roadmap:** https://raw.githubusercontent.com/brooket-brooket/knowledge-base/main/docs/ai-knowledge-base-roadmap.md

## Maintaining over time

- **Edit in Obsidian** — it's the source of truth
- **Run `kb-sync`** after meaningful updates — not every tiny edit, just when you're happy with changes
- **Add new docs** (design principles, domain context, examples portfolio) by creating them in the `docs/` folder and adding their raw GitHub URLs to the portable CLAUDE.md
- **Quarterly review** — reread each doc and ask: does this still sound like me? What's shifted?
