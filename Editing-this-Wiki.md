# Editing this Wiki

**What this page covers:** how these wiki pages are stored and published, and the rendering conventions
that keep links working on the GitHub-hosted wiki. The wiki is a **separate git repository** from the
main project - editing it never touches the code repo.

---

## Why it's a separate repo

These pages are the GitHub wiki, which GitHub hosts as its own git repository at
`https://github.com/EverNife/EverNifeCore.wiki.git` - distinct from the main
`EverNifeCore` code repo. In a working checkout they live in the `wiki/` directory, which the main repo
**excludes** (`/wiki/` is listed in `.git/info/exclude`). Consequences:

- The main repo does **not** track `wiki/` - a stray `git add -A` in the code repo won't pick up the
  Markdown, and the main repo's `git status` stays clean.
- The two repositories are versioned independently. Publishing a wiki change is a push to the **wiki
  remote**, never a commit in the code repo.
- Commit and push the wiki **only when asked** - the same rule as the code repo.

---

## The edit → publish flow

Everything happens inside `wiki/`, against the wiki repository:

```bash
cd wiki

# ...add or edit Markdown pages...

git add New-Page.md _Sidebar.md      # add the page AND link it in the sidebar
git commit -m "Wiki: add New-Page"
git push                             # -> the wiki remote, not the code repo
```

When you add a page, two things must travel together:

1. **The file**, named to match its title - `Editing this Wiki` → `Editing-this-Wiki.md`. GitHub maps
   spaces in the title to hyphens in the filename and in the URL.
2. **A sidebar entry** in `_Sidebar.md`. Navigation is manual; there is no auto-generated tree. The
   sidebar is the single source of page order and structure.

---

## Rendering conventions

The rules that actually bite when GitHub renders these pages:

### Never put a piped wiki-link inside a table

In a GitHub-flavored Markdown table, `|` separates columns. A piped wiki-link `[[Text|Page]]` also uses
`|`, so the table parser splits the cell at that pipe first and the link never forms.

- In a table, use a **Markdown link** instead: `[Command Framework](Command-Framework)`.
- Outside tables, `[[Text|Page]]` works fine.

To catch regressions:

```bash
grep -rnE '^\|.*\[\[[^]]*\|[^]]*\]\]' *.md    # piped wiki-links in table rows - should be empty
```

### Link forms that work

| Form | Where |
|---|---|
| `[[Page Name]]` (bare wiki-link) | everywhere, tables included |
| `[[Display Text\|Page-Name]]` (aliased wiki-link) | **only outside tables** |
| `[Display Text](Page-Name)` (Markdown link) | everywhere - the safe choice inside tables |

A page file `Foo-Bar.md` is addressed as `[[Foo Bar]]` or `[Foo Bar](Foo-Bar)`. This wiki uses Markdown
links throughout (including the sidebar) for one consistent form.

### Anchors

GitHub auto-generates a heading anchor per heading: lowercase, spaces → `-`, punctuation stripped
(`## The default set` → `#the-default-set`). For a custom anchor, drop a literal
`<a id="my-anchor"></a>` and link to `#my-anchor`.

### Versions are maintained by hand

There is no auto-stamping. Keep coordinates consistent: the current version is **3.0.1**
(`br.com.finalcraft:evernifecore-minecraft:3.0.1`, repo `https://maven.petrus.dev/public`). Find stale
ones with `grep -rn "evernifecore-minecraft:[0-9]" *.md`, but don't blindly mass-replace bare version
strings - dependency versions live here too.

### Language and accuracy

- The wiki is written in **English**, matching the codebase convention.
- **Docs follow the code.** Order of trust: test > code > javadoc > spec. Every code sample must use
  real, current classes and methods - verify the signature in the sources before writing it down. When
  the subject is a database detail owned by EveryDatabase, link to its wiki
  (`https://github.com/EverNife/EveryDatabase/wiki/<Page>`) rather than restating it here.

### Special pages

- `_Sidebar.md` - the left navigation. Add every new page here.
- `_Footer.md` - the footer shown on every page.
- `Home.md` - the landing page.

Keep one `# H1` title per page.

---

## See also

- [Project Layout](Project-Layout) - the code repo the wiki documents.
- [Building from Source](Building-from-Source) - building EverNifeCore itself.
- [Home](Home) - the wiki landing page.
