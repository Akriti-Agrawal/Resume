# Akriti Agrawal – Resume

My resume as LaTeX source, in two versions built from the same file:

- **One-page resume** (`resume.tex`): what to send with applications. It must fit on exactly one page.
- **Master resume** (`resume-master.tex`): everything, with no page limit. It is `resume.tex` with the `\masteronly{...}` content switched on.

A GitHub Action compiles both on every change to `main` and publishes them as a new GitHub Release.

**Latest one-page PDF:**
- View in browser: https://akriti-agrawal.github.io/Resume/Akriti_Agrawal_Resume.pdf
- Download: https://github.com/Akriti-Agrawal/Resume/releases/latest/download/Akriti_Agrawal_Resume.pdf

**Latest master PDF:**
- View in browser: https://akriti-agrawal.github.io/Resume/Akriti_Agrawal_Resume_Master.pdf
- Download: https://github.com/Akriti-Agrawal/Resume/releases/latest/download/Akriti_Agrawal_Resume_Master.pdf

## Editing

1. Edit `resume.tex` (on GitHub with the pencil icon, or locally). All content lives there; `resume-master.tex` only switches on the master-only parts.
   - Content for both versions: write it as usual.
   - Content for the master resume only: wrap it in `\masteronly{...}`, e.g. `\masteronly{\item ...}` for a bullet or `\masteronly{\entry{...}{...}{...}}` for an entry. Leave at least one `\item` outside `\masteronly` in each list, or the one-page build fails.
2. Commit and push to `main`.
3. The **Build resume PDF** action compiles both versions, checks them (one-page version is exactly one page; no Type 3 fonts; text extracts), and creates a new release. It also publishes both PDFs to GitHub Pages (`gh-pages` branch). The links above always point to the newest version.

If the one-page check fails after you add something, move less important content into `\masteronly{...}`.

You can also run the build by hand from the **Actions** tab ("Run workflow").

## Building locally

You need a TeX distribution with the `ebgaramond` and `fontawesome5` packages (TeX Live full or MacTeX includes them; on Debian/Ubuntu: `texlive-latex-extra texlive-fonts-extra`).

```bash
latexmk -pdf -jobname=Akriti_Agrawal_Resume resume.tex
```

```bash
latexmk -pdf -jobname=Akriti_Agrawal_Resume_Master resume-master.tex
```

or, without latexmk, run `pdflatex -jobname=<name> <file>.tex` twice for each.

Optional checks (poppler-utils):

```bash
pdfinfo Akriti_Agrawal_Resume.pdf | grep Pages   # should be 1
pdffonts Akriti_Agrawal_Resume.pdf               # no "Type 3"
pdftotext Akriti_Agrawal_Resume.pdf -            # readable text
```
