# Portfolio: working notes for Claude

Patrycja's portfolio, served by GitHub Pages from this repository's root.
She writes in Polish; reply in Polish. Site copy is in English, first person.

## How the site is built
- Everything lives in `index.html`: one page with hash routing. Edit this file directly; there is no build step.
- Data arrays near the top of the script:
  - `P` is the projects.
  - `W` is the websites.
  - `G_BASE` is the Play grid.
- Each project has `short` (Works list), `line`, `about`, `story` (one paragraph on its page), `meta` rows and its images.
- `CFG` holds the About lead.
- `LAYOUTS[id]` holds hand-set image grids. Open `index.html?edit` for the layout editor. "Copy layout" gives a line like `layout <id>: [...]`, which goes into `LAYOUTS`.
- Images are in `img/`, Play media in `pg/`, videos in `vid/`.

## Publishing
1. Show her the change before publishing. Push only when she says so ("wrzuć", "publikuj" and the like).
2. Check the script still parses: extract the `<script>` blocks and run `node --check`.
3. Commit as `Patrycja Górka <patrycjagorka-dev@users.noreply.github.com>`, then push to `main`.
4. Wait for the Pages build to finish, then check https://patrycjagorka-dev.github.io/portfolio/

## Content rules
- Write in her own words; don't copy phrasing from other designers' sites.
- Avoid lists of three things in a row ("X, Y and Z") repeated across the copy.
- Tint is a **concept** identity for a design studio. Always say concept (meta row `Type: Concept`, no Client). Never present it as a real client or her own studio. Its images are old fashion illustrations: pre-1931 only, no magazine masthead.
- The book "Przecież nie będę płakać" (Surely I Won't Cry) is not "self-published". She wrote the texts, made the paper cut-out illustrations and designed it. Polish titles get an English translation in brackets.
- Never claim lettering or type design.
- Nothing that shows private addresses (letterheads, business cards with addresses).
- The contact email on the site is public by her choice.

## Design rules
- Fonts: Inter (small text) and Inter Tight (large lines) from Google Fonts. Never commit font files; licensed fonts must not go into this public repo.
- No grey body text. Lines stay 1px.
- The Works hover card animation is desktop only (`hover: hover`).
