# Learning Resources — Personal Learning Atlas

A static, responsive, dependency-free learning repository with seven subject collections, a homepage, a searchable library, and six themes.

## Start

Upload the entire folder to any static web server and visit `index.html` through `http://` or `https://`.

To test locally, open a terminal in this folder and run:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. **Do not double-click the HTML files:** browsers may block JavaScript `fetch()` calls to JSON over `file://`.

## Pages

- `index.html`: homepage, subject cards, global search, favorites and discovery
- `design.html`: original design collection, including style guide
- `web-development.html`: web development and frameworks
- `computer-science.html`: programming, databases, algorithms and system design
- `maker-lab.html`: self-hosting, electronics and home automation
- `hobbies.html`: outdoors, photography, architecture, woodworking and crafts
- `humanities.html`: language, books, history, geography and cinema
- `creative-tools.html`: Office, Adobe CC, Figma and productivity
- `library.html`: global index, search, subject/type filters, favorites

## Architecture

- `css/base.css`: shared layout and components
- `css/themes/*.css`: six color schemes, Modern Light Blue by default
- `js/app.js`: shared renderer, search, filtering, navigation and favorites
- `data/catalog.json`: registry of pages and their JSON data files
- `data/*.json`: editable resource collections

To add a resource, edit its subject's JSON file. Each section contains an array of objects with `id`, `name`, `url`, `description`, `type`, `tags`, and `featured`. Keep IDs unique. To add a page, create its HTML template and data file, then register it in `data/catalog.json` and add it to shared navigation in the template pages. For many new pages, consider a small local generator script to avoid manual navigation updates.

Favorites and the theme are saved in browser localStorage. They do not sync across devices. Links are curated starting references and may change over time; no automated link verification is included.

No database, build process, account, tracking, CDN or runtime external library is required.
