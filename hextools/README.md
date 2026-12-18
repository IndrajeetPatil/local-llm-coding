# hextools

This folder contains the artwork and scripts for the hex sticker logo and the
GitHub social preview card.

## Generating the logo

The sticker artwork is `data.svg`, an original vector drawing: a laptop
terminal that sends requests to, and gets responses from, a local model chip
marked with a sparkle. `sticker.py` is a self-contained
[uv script](https://docs.astral.sh/uv/guides/scripts/): its dependencies are
declared inline, and it downloads the Rubik (title) and Aller (URL) fonts on
first run.
Regenerate the sticker from the repository root with:

```bash
./hextools/sticker.py
```

The sticker is written to `docs/images/logo.png`, and a small copy to
`docs/images/favicon.ico` for the documentation site.

## Generating the social card

`social-card.R` renders `docs/images/social-card.png`, the 1280 × 640 GitHub
social preview: the sticker on paper beside the title, tagline, and URL. It
needs the Fraunces and Hanken Grotesk fonts installed. Run it after
`sticker.py` so it picks up the current sticker:

```bash
Rscript hextools/social-card.R
```

Upload the image under **Settings → General → Social preview**.
