# AI Ethics Lab website

Source of [theaiethicslab.com](https://theaiethicslab.com), the website of the AI Ethics Lab at Boston University (formerly the Mind and Morality Lab, 2017–2025).

Plain HTML, served by GitHub Pages from the `main` branch. There is no build step: edit the HTML files directly and push. DNS is at Porkbun; HTTPS is enforced in the repository's Pages settings.

## Files

- `index.html` — home page. In the "Highlights" section, "Featured writing" (`ul.lpubs`) is a list Victor pinned by hand (Dec 2026); change it only when he asks. "Recent events" (`ul.levs`) shows the three most recent events.
- `publications.html` — writing on AI by current lab members, grouped by year (`section.year`), newest first. Each item is an `li.pub` with `data-a="Author Name"`; the author filter chips and the "N pieces" count at the top must match.
- `events.html` — talks and conferences since 2017, grouped by term (`section.term`), newest first. Each item is an `li.ev` with `data-k="talk"` or `data-k="conference"`; the "N events" count is computed by the page script.
- `members.html` — current members and alumni.
- `404.html`, `sitemap.xml`, `robots.txt`, `CNAME`, `.nojekyll` — site plumbing. Update `<lastmod>` in `sitemap.xml` when a page changes.

## Conventions

- Copy the markup of a neighbouring item when adding one; keep curly quotes and en dashes as in the existing text.
- Event posters: a thumbnail in `img/posters/` that fits within 360×480 px and a full version in `img/posters/full/` at most 2400 px tall, both JPEG, same file name (`YYYY-speaker-or-title.jpg`). The thumbnail's `width`/`height` attributes must match the file. If no poster exists, use a 4:5 headshot of the speaker (360×450 thumbnail) with `aria-label="View photo: Name"`.
- Publications by students and other non-faculty members are checked with Pangram before listing; pieces scoring 30% AI or more are left off.
- Only writing about artificial intelligence goes on the publications page.
