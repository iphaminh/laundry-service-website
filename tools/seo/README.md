# SEO sync tools

Not part of the website (`.vercelignore` keeps `tools/` off the live site).

- `build_seo.py` rebuilds every page's SEO `<head>` tags, the JSON-LD blocks
  (business, prices, FAQ, breadcrumbs), `robots.txt`, `sitemap.xml` and
  `llms.txt`. It reads only the hero summary, the FAQ and the dry-cleaning list
  from the pages; the page titles and descriptions, the per-lb prices, store
  and attendant hours, delivery terms, address, phone, email and most of
  `llms.txt` are typed in the script. When one of those changes, search this
  script and `verify_seo.js` for the old value and update every hit, then run:

      python3 tools/seo/build_seo.py

  Edit the `SITE` constant at the top (and in `verify_seo.js`) when the primary
  domain changes.

- `verify_seo.js` checks the result in a browser (JSON-LD parses, NAP matches,
  FAQ and price markup match the page, one H1, title/description lengths, no
  sideways scroll). Start a local server first:

      python3 -m http.server 8000 &    # or in a second terminal
      NODE_PATH=$(npm root -g) node tools/seo/verify_seo.js
      kill %1
