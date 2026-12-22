# Portfolio site — Abdullah Mohamed Taha

A seven-page static site. No build step, no frameworks, no external fonts or
CDN files, so it works offline and on GitHub Pages as-is.

## Files

Upload **all of these to the same folder** (the root of the repository). The
names matter: the pages link to each other by file name, and `index.html`
loads `avatar.jpg` and `styles.css` from the same folder.

```
index.html                        home
about.html                        about, skills, education, languages
projects.html                     the three project cards
project-retail-platform.html      Retail Data Platform (team project, DEPI)
project-daily-pipeline.html       Daily Weather Data Pipeline (solo)
project-student-performance.html  AI-Based Student Performance Prediction
contact.html                      email, phone, LinkedIn, GitHub
styles.css                        one shared stylesheet for every page
avatar.jpg                        the portrait
```

`index.html` must keep that name. It is the page GitHub Pages serves at the
bare address.

## Publishing on GitHub Pages

1. On github.com, create a new **public** repository named exactly
   `abdullah-mohamed-da.github.io`.
   (Any other name also works; the address just gains a path — see below.)
2. In the repository: **Add file → Upload files**, then drag in every file
   listed above. Commit.
3. **Settings → Pages**. Under *Branch* choose `main` and `/ (root)`. **Save**.
4. Wait a minute or two. The site is at:

   `https://abdullah-mohamed-da.github.io/`

If the repository has a different name, the address becomes
`https://abdullah-mohamed-da.github.io/<repository-name>/`. Nothing in the
files needs to change for that: every link is relative.

A 404 straight after the first deploy is normal. Wait two more minutes and
reload.

## Editing later

- **The photo.** Replace `avatar.jpg` with another file of the same name.
  Keep it square; the stylesheet crops it to a circle and centres it.
- **Colours and type.** All of it lives in the `:root` block at the top of
  `styles.css`. Changing `--accent` changes the accent colour on every page.
- **Adding a project.** Copy `project-daily-pipeline.html`, change the text,
  then add a matching card to `projects.html`.

## Where the facts come from

Every number and claim on these pages is taken from his public repositories,
not from memory:

- `github.com/abdullah-mohamed-da/cloud-retail-data` — the team platform. The
  figures 112,108 fact rows, zero orphan keys, 21 reconciliation checks,
  R$ 13,496,408.43 revenue and R$ 2,241,259.09 freight come from its
  dimensional model documentation, its run results and its reconciliation
  notebook.
- `github.com/abdullah-mohamed-da/daily-data-pipeline` — the solo pipeline. The
  daily schedule, the 14 checks and the run count come from its workflow file,
  its `pipeline/run.py` and its Actions history.
- Education and languages come from his CV.

Two things deliberately left off the site: there is no public repository for
the student performance project, so that page says so instead of linking to
nothing; and production Gold is described as Parquet with Delta Lake as a
demonstration on an isolated path, which is what the repository says.
