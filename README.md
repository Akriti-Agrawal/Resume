# Akriti Agrawal – Resume

My resume as LaTeX source. A GitHub Action compiles it on every change to `main` and publishes the PDF as a new GitHub Release.

**Latest PDF:**
- View in browser: https://akriti-agrawal.github.io/resume/Akriti_Agrawal_Resume.pdf
- Download: https://github.com/Akriti-Agrawal/resume/releases/latest/download/Akriti_Agrawal_Resume.pdf

## Editing

1. Edit `resume.tex` (on GitHub with the pencil icon, or locally).
2. Commit and push to `main`.
3. The **Build resume PDF** action compiles it, checks it (exactly one page, no Type 3 fonts, text extracts), and creates a new release. It also publishes the PDF to GitHub Pages (`gh-pages` branch). Both links above always point to the newest version.

You can also run the build by hand from the **Actions** tab ("Run workflow").

## Building locally

You need a TeX distribution with the `ebgaramond` and `fontawesome5` packages (TeX Live full or MacTeX includes them; on Debian/Ubuntu: `texlive-latex-extra texlive-fonts-extra`).

```bash
latexmk -pdf -jobname=Akriti_Agrawal_Resume resume.tex
```

or, without latexmk, run `pdflatex -jobname=Akriti_Agrawal_Resume resume.tex` twice.

Optional checks (poppler-utils):

```bash
pdfinfo Akriti_Agrawal_Resume.pdf | grep Pages   # should be 1
pdffonts Akriti_Agrawal_Resume.pdf               # no "Type 3"
pdftotext Akriti_Agrawal_Resume.pdf -            # readable text
```
