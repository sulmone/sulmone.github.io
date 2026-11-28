# sulmone.github.io

A small static website that presents the research in
[sulmone/ai-research](https://github.com/sulmone/ai-research) and
[sulmone/ai-research-gpl](https://github.com/sulmone/ai-research-gpl). As a GitHub user site it is
served at <https://sulmone.github.io/>.

The site is plain HTML and CSS. It has no build step, no JavaScript, no external fonts, scripts or
trackers. Results are set like inference rules (premises over a bar, the result below); status marks keep
one shape each, so colour is never the only signal. Four figures in `assets/` are copies of SVG figures in `ai-research`; the fifth,
`assets/bach-bridge-trust-chain.svg`, was drawn for this site (D2 source beside it).

## Files

| Path | What it is |
|---|---|
| `index.html` | overview: what this is (the title set as a rule from the two starting claims, with a key to the marks), the two questions, headline findings, the projects grouped by question (each title links to its section), the checks, the repositories, the AI disclosure |
| `projects.html` | a contents block, then one section per project (stable ids: `every-curve`, `barriers`, `rigorous-factoring`, `grh-consequences`, `bach-bridge`, `tilttheory`): status, premises and results, what is new and what is not, limits, figure, links to README, paper and code |
| `checking.html` | how the work is checked, the committee record, and the limits of the process |
| `404.html` | page for missing addresses (styles inline) |
| `assets/site.css` | the only stylesheet; light and dark mode follow the system setting |
| `assets/*.svg` | figures copied from `ai-research`, the bridge figure drawn for this site, and the site icon |
| `assets/bach-bridge-trust-chain.d2` | D2 source of the bridge figure (`d2 --theme 0 --pad 20 bach-bridge-trust-chain.d2 bach-bridge-trust-chain.svg`) |
| `SOURCES.md` | the source sentence for every claim on the site |
| `tools/check_site.py` | checks that the HTML parses, that every link resolves, and that the files to publish hold no private terms |
| `robots.txt`, `.nojekyll` | allow indexing; serve the files as they are, without Jekyll |
| `LICENSE` | Apache License 2.0 |

## Preview locally

```sh
python3 -m http.server -d . 8000
```

Then open <http://localhost:8000/>.

## Check before publishing

```sh
python3 tools/check_site.py                      # HTML parses; internal links and #anchors resolve; private terms
python3 tools/check_site.py --repos ../         # also: every GitHub link points at a file in the local clones
```

The second form expects clones of `ai-research` and `ai-research-gpl` in the given directory. The
GitHub links use the branch `main`, so the files must be committed and pushed there.

## Publish with GitHub Pages

1. Create the repository `sulmone/sulmone.github.io` on GitHub and push this folder to its `main` branch.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, then choose the branch
   **main** and the folder **/ (root)**. Save.
4. After a minute or two the site is at <https://sulmone.github.io/>.

The site also works under another repository name (a project site, for example
`https://sulmone.github.io/research/`), because every internal link is relative. The one exception
is the "home page" link in `404.html`, which points to `/`; change it to `/research/` (or the
repository name) for a project site.

## Updating

The repositories are the source of truth. When a project's status or result changes, change the
text here to match its README, update the row in `SOURCES.md`, change "Last updated" in the footer
of each page, and run `tools/check_site.py`.

## License

Apache License 2.0; see [LICENSE](LICENSE). Four figures are copied from `ai-research`
(Apache-2.0). `assets/bach-bridge-trust-chain.svg` and its source were drawn for this site from
public facts (repository and package names, dependency order, links) and are Apache-2.0 too.
