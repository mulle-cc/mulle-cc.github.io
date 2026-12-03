# mulle-cc.github.io

Landing page for [mulle-cc](https://github.com/mulle-cc/mulle-cc), the
C and Objective-C compiler being built for the mulle ecosystem.

**Status: not yet released.** A floating diagonal sash stays pinned below the
topbar and overlays the page as it scrolls; the compiler is still in
development.

- **Live site:** https://mulle-cc.github.io/
- **Stack:** hand-written HTML + CSS, with `application/ld+json` metadata.
  GitHub Pages serves the repository directly.
- **Social preview:** `assets/social.png` (1200×675) is the OpenGraph/Twitter
  card, referenced as `assets/social.png?v=2`. `assets/social.svg` is the
  editable source; regenerate with
  `rsvg-convert -w 1200 -h 675 assets/social.svg -o assets/social.png`.
  Bump the `?v=` query whenever the card changes, because Slack, Twitter and
  friends cache the image URL for a long time.
- **Machines:** `llms.txt` carries the same story as prose for AI assistants
  and is advertised via `<link rel="alternate" type="text/markdown">`.
- **Favicon:** `assets/favicon.svg` (`cc` in a hairline box on ink).

## Style

"Neon signage": a blue-black ground with a violet wash and a rising green
glow, a faint engineering-paper grid, thin violet wireframe lines, a violet
primary with a spring-green signal accent, one strip of hazard tape, an SVG
route diagram and mono labels, a serif display face against mono. It is a
sibling of mulle-core's lava, mulle-sde's amber CRT and mulle-objc's cyan
wireframe, and set apart from MulleUI's magenta-orange — same lively dark
family, its own color.

Everything visible is semantic HTML and CSS. The mobile menu is `<details>`.

## Sections

1. Hero — "Objective-C in. C out.", one factual paragraph, no buttons
2. `#pipeline` — "The mulle-cc compiler / transpiler.": one SVG route where the
   programs drive the stages — `mulle-cc` at the input and the outputs,
   `mulle-cpp` at the preprocessor, `mulle-cc-lsp` reading
   the tree. The headline output is C, drawn as a fourth station on the rail
   with any C compiler (`cc`) consuming it; `.ir` and `.o` (x86-64/arm64,
   ELF/Mach-O, DWARF/STABS) dangle alongside. Below the figure, the same
   section lists the compiler libraries and driver, plus `mulle-cc-arm64`.
3. `#projects` — a responsive grid of the neighbouring repositories, each
   card linking to its GitHub repo

## Local preview

Open `index.html` in a browser. GitHub Pages publishes the repository root
directly (`.nojekyll` is present), so pushing is deploying.

## Deploy

GitHub Pages serves the `master` branch root directly as a legacy build —
no workflow, no Jekyll. The repository is public, and the site is published at
<https://mulle-cc.github.io/> with HTTPS enforced. Push to `master` to deploy:

```sh
git push origin master
```

## License

BSD-3-Clause, same as mulle-cc.
