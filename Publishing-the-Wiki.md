# Publish these pages to GitHub Wiki

The `wiki/` directory contains ready-to-copy Markdown pages. `Home.md` is the
landing page and `_Sidebar.md` is the navigation sidebar. Wiki pages are stored in
a **separate Git repository** from the normal XZLS source repository.

These instructions do not publish anything until you run the final push yourself.

## First-time setup

1. Open [the XZLS wiki](https://github.com/pparaxan/xzls/wiki).
2. If necessary, enable Wiki in the repository settings and create an initial
   Home page through GitHub's UI.
3. Open a terminal in a directory where you want the separate wiki checkout.
4. Clone the wiki repository:

```sh
git clone https://github.com/pparaxan/xzls.wiki.git
cd xzls.wiki
```

If cloning fails because the wiki has not been initialized, create the first page
on GitHub and retry. If authentication fails, fix your Git credentials; changing
these Markdown files does not grant repository access.

## Copy and review the pages

From inside the **wiki checkout**, copy the Markdown files from your source checkout:

```sh
cp /path/to/xzls/wiki/*.md .
git status
git diff
```

Replace `/path/to/xzls` with the actual source checkout path. The `*.md` pattern
includes `_Sidebar.md`. On Windows, copy the same files with your file manager or
the equivalent shell command. Copy the files **into the wiki repository root**,
not into a nested `wiki/` subfolder there.

Inspect the changes before continuing. Copying does not delete old wiki pages; if
an obsolete page should go away, remove that specific page intentionally and review
the resulting deletion. Do not use an indiscriminate cleanup command on an existing wiki.

The source-evidence links target the reviewed commit `b8f5b03`. Make sure that
source commit and the schema updates are pushed to the main repository before
publishing a wiki edition that links to them. Publishing the wiki cannot publish
unavailable source commits or update the schema URL by itself.

## Commit and publish

```sh
git add -- '*.md'
git commit -m "Document XZLS features and configuration"
git push
```

`git push` updates the wiki's configured branch/remote. Review your checkout's
branch and remote if it is not the default setup. Updating the source repository's
`wiki/` directory alone does not update GitHub's separately stored wiki.

The pages use links such as `[Formatting](Formatting)`, which resolve to wiki page
slugs. Keep the filenames and links together when renaming pages. `_Sidebar.md`
and `Home.md` have special jobs; do not rename them to a generic README.

## GitHub's reference

GitHub documents [wiki Git workflows and filenames](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
and the special [`_Sidebar` naming convention](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki).
