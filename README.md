# orthic
Orthic shorthand resources

## Editing Locally
### Initial Setup
- Clone to get the repo
- cd into the repo
- Configure Ruby version management as you like it (rbenv, asdf, rvm, etc.) so you can Ruby
    - As of 2024-08-18, GitHub Pages is using Ruby 3.3.4, per [Github Pages Dependency Versions](https://pages.github.com/versions/).
- `bundle install` so you have all the dependencies
- Make sure you have `mkcert` installed
- `mkcert localhost` so you get a cert and key for Jekyll to serve your site via HTTPS locally.

### Live Editing
Run:

```
bundle exec jekyll serve --incremental --livereload --ssl-cert localhost.pem  --ssl-key localhost-key.pem --host localhost --baseurl ''
```

Then open the URL it shows as the server address, which is usually https://localhost:4000/.

## Adding a weekly reading

Readings are Jekyll collection documents under `_readings/<series>/`.
The Nasruddin series has an unpublished starter at
`_readings/nasruddin/001.md`.

1. Copy the starter to the next zero-padded story number (or edit it for story 1).
2. Set the title, integer `number`, style (e.g. Fully-written style, Ordinary style,
   Abbreviated style), and `image` to the appropriate site-relative image path.
3. Save the handwritten image under `assets/reading/<series>/` with the same
   number and paste the original story text into the Markdown body.
4. Remove `published: false` when the reading is ready.

The entry URL is `/reading/<series>/<filename-without-extension>/`, and the
series index and previous/next links are generated in numeric story order.
The image field also supplies the social preview through jekyll-seo-tag.
The original text appears under a collapsed Key disclosure; shared source
and license information comes from `_data/reading_series.yml`.

To add a series, add its metadata to that data file, create an index page
using the `reading-series` layout, and link it from Reading Material.

For a draft preview, run Jekyll with the additional `--unpublished` flag.
