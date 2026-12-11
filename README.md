# Changelog Builder

Paste `git log` output and get release notes grouped by Conventional Commits type, the next version number with the reason for it, and Markdown to copy.

**Live:** https://thiraphat-ps-dev.github.io/changelog-builder/

One HTML file. No build step, no dependencies, no network requests.

## What it does

- **Groups commits by type.** Breaking changes first, then features, fixes and performance. Docs, refactor, test, chore, ci, build, style and revert commits are folded below them. Each commit appears once: a breaking `feat` is listed under Breaking changes, not under Features as well.
- **Shows scope and references.** `fix(cart): stop the total going negative (#14)` becomes **cart:** stop the total going negative, with `#14` and the short hash kept as references.
- **Suggests the next version.** Type the current version (`1.2.0`, `v1.2.0` or `1.2.0-beta.1`). A breaking change gives a major bump, a feature a minor one, anything else a patch. For a 0.x version a breaking change raises the minor number instead, and the page says so. One line states the reason, for example "1 breaking change → major".
- **Reads tags.** If the log has decorations such as `(tag: v1.2.0)`, only the commits above the newest tag are used and the current version is filled in from that tag. A checkbox switches this off.
- **Drops merge commits and says how many.** "Merge pull request #12 from …", "Merge branch …" and commits with a `Merge:` header are left out unless you tick "Keep merge commits".
- **Keeps commits that follow no convention.** They are counted and listed under Other, never dropped. Commits written as `type: text` with a type the tool does not group (`wip:`, `README:`) are counted separately and listed there too.
- **Writes Markdown.** A `## [1.3.0] - YYYY-MM-DD` heading in the Keep a Changelog style, one `###` section per group, and a copy button. With a repository URL, `#123` and hashes become links and a compare link is added under the notes.

## Input it understands

- `git log --oneline`
- The default `git log` output (commit, Author and Date lines, then the indented message and body), including `Merge:` lines
- `git log --pretty=format:"%h %s"` and `"%H %s"`
- Any of these with `--decorate`, for example `(HEAD -> main, tag: v1.2.0)`
- `git log --oneline --graph`: the graph characters are ignored
- `git log --pretty=format:"%s"`: subjects only, so the notes have no hashes
- Windows line endings and colour codes copied from a terminal

The format is detected from the text. Breaking changes are read from `type(scope)!:` in every format, and from a `BREAKING CHANGE:` or `BREAKING-CHANGE:` footer in the default format, the only one that has bodies. Reverts are read from `revert: …` and from `Revert "…"`.

## Limits

- It reads the pasted text only. It does not run git or contact the repository, so it cannot check that a tag, issue or commit exists, and the suggested version is a reading of the commit messages, not of the code.
- One-line formats have no bodies. A commit whose only breaking marker is a `BREAKING CHANGE:` footer is not seen as breaking there. The page says this whenever a one-line format is detected.
- The log has to be newest first, as git prints it. With `--reverse`, "only commits after the latest tag" picks the wrong side.
- "Latest tag" means the first tagged commit from the top of the text, not the highest version number.
- A revert does not remove the commit it reverts. Both are listed, and a reverted feature still counts towards a minor bump.
- A commit that is not breaking and not a feature gives a patch bump, even if the log holds only docs or chore commits.
- `fix:no space` (nothing after the colon) is treated as following no convention. The footer keyword must be upper case, as the Conventional Commits specification requires.
- In one-line formats, a subject that starts with a single word in brackets, such as `(wip) tidy up`, is read as a branch decoration and the word is removed from the subject. A subject that starts with seven or more hex characters and no hash before it is read as a hash.
- `git log -p` and `--stat` are not supported. Diff lines indented by four spaces would be read as part of a commit body. Other stray lines are ignored and counted.
- Links use GitHub paths: `/issues/123`, `/commit/<hash>` and `/compare/a...b`. Other hosts may need different paths. `#123` always links to `/issues/123`, which GitHub redirects for pull requests.
- The compare link is added only when the log contains a tag whose version equals the current version field, because the tag naming for the new release is copied from it.
- Markdown in commit subjects is passed through as written. Only `<` outside backticks is escaped, so that text such as `<Modal>` stays visible.
- Prerelease versions are read but never suggested: from `1.2.0-beta.1` the suggestion is the release it leads to (`1.2.0`), the same arithmetic as `npm version`.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request it could make. Nothing is stored.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4184
```

The parsing and version logic can be checked with Node, against log output generated by git in `fx/`:

```bash
node test.js
```

## License

MIT
