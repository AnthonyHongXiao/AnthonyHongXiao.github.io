# Academic homepage

- Publications and selected projects: `data/research.toml`. Images and titles link to papers or project pages.
- Artwork and photography: `content/gallery.md` → `/gallery/`. The former archive URL redirects here for old gallery bookmarks.
- Talk and workshop links: `content/talks.md` → `/talks/`.
- The CV is built from `cv/Anthony_Hong_CV.tex` and served at `/pdfs/Resume_AnthonyHong.pdf`.
- The ICLR 2027 [acceptance decision](https://openreview.net/forum?id=svzf40s02V&noteId=rTRngQ9PsB) and the [NeurIPS 2026 PhysWorldAI Workshop poster](https://openreview.net/forum?id=0YMg3VT7hc) are listed separately. Each thumbnail shows Figure 1 of the corresponding paper.

## Maintenance

Edit `data/research.toml` for cards. Keep workshop publications explicitly labeled as workshops. Do not imply that a submission is accepted.

Preview without modifying the tracked `public/` build:

```sh
hugo server --bind 127.0.0.1 --port 1313 --destination /private/tmp/anthony-profile-server
```

Rebuild the CV:

```sh
mkdir -p /private/tmp/anthony-cv-build
pdflatex -interaction=nonstopmode -halt-on-error -output-directory /private/tmp/anthony-cv-build cv/Anthony_Hong_CV.tex
pdflatex -interaction=nonstopmode -halt-on-error -output-directory /private/tmp/anthony-cv-build cv/Anthony_Hong_CV.tex
cp /private/tmp/anthony-cv-build/Anthony_Hong_CV.pdf static/pdfs/Resume_AnthonyHong.pdf
```

## Sources and layout references

- Fellowship: https://kenkennedy.rice.edu/sponsored-fellowships
- Rishit Dagli: https://rishitdagli.com/ — compact bio and publication metadata.
- Yousuf Soliman: https://www.yousufsoliman.com/ — visual paper entry points.
- Oded Stein: https://odedstein.com/ — minimal navigation and concise biography.

These pages inspired the structure only; their source code and assets were not copied.
