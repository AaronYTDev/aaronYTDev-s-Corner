# aaronYTDev's Corner

Source for my site: https://aaronytdevs-corner.netlify.app/

Plain HTML, CSS, and a little vanilla JavaScript. No build step, no npm, no
bundler. Netlify serves the files in this repository as they are.

## Structure

```
index.html            Home page
TPOAF.html            "The Plaster Of All Files", shared files
colophon.html         How the site is built
fileremoved.html      File removed page
404.html              Not found page, used automatically by Netlify
articles/             The writing section
  index.html            Post index
  template.html         Template for new posts
  *.html                Individual posts
assets/
  css/style.css       Shared theme, light and dark
  js/main.js          Theme toggle, mobile nav, active links, reading progress
_redirects            301 from the old /example.html path
sitemap.xml           Page list for search engines
robots.txt            Crawl rules and the sitemap location
```

## Theme

White by default, near-black in dark mode, with a single green accent. The
choice goes into `localStorage`. If a visitor has never picked one, the page
follows their `prefers-color-scheme` instead.

The palette is a small set of custom properties at the top of `style.css`.
Changing a theme means changing those values, not the rules below them. The
body face is the system UI sans; monospace is used only for code.

## Adding a post

1. Copy `articles/template.html` to a new file in `articles/`.
2. Fill in the title, date, writer, and body.
3. Link it from `articles/index.html`, and from the Writing block on
   `index.html` if it belongs in the top four.

The post count on the writing index is counted from the page at load time, so
only the static fallback number in the HTML needs a bump.

## Conventions

- Semantic HTML, one `h1` per page, headings in order.
- Internal links are relative; the 404 page uses root-relative paths.
- New pages copy the header and footer from `index.html` unchanged.
- Body copy uses straight sentences and full stops. No filler.

## License

See [LICENSE](LICENSE).
