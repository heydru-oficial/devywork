# devywork

Static snapshot of [devywork.com](https://devywork.com/), preserved before
the domain lapses (registration expires 2026-09-14, will not be renewed).

- `index.html` — the site's HTML, fetched as-is from the live page on
  2026-08-17.
- `images/libro_peque_final.png` — the one local image the page references.

## Known limitation

The page's signup form posts to `./generator_book.php`, a server-side
script that isn't part of this snapshot (PHP has no equivalent on static
hosting like GitHub Pages). The page will render correctly, but the form
won't submit anywhere until/unless a replacement backend is wired up.
