# merlos.org

Source code of [merlos.org](http://www.merlos.org), my personal website.

In the web you can find some articles about things I am interested in as well as more info about me (ego zone xD).

# Geeky stuff

* The web is built using [jekyll](http://www.jekyllrb.com) (no database, simple update awesome!)
* It also uses the iconset provided by [fontawesome](http://fortawesome.github.io/Font-Awesome/icons/)
* To provide partial support of multilingual, I followed [this article from Sylvain Durand](http://sylvaindurand.org/making-jekyll-multilingual/)
* Redirecting webpages: http://joshualande.com/redirect-urls-jekyll-github/

# Adding a product

There is a [**Products**](http://www.merlos.org/products/) page that lists the apps, tools and
web services I have built. Everything on it is driven by a single list, so adding or removing a
product is a **one-file change** in `_data/products.yml`.

To add a new product, copy one of the existing blocks and fill in the fields:

```yaml
- name: My New Tool            # human name, as you want it shown
  slug: my-new-tool            # short id, lowercase, no spaces (used for file names)
  description: One or two sentences about what it does and why it's cool.
  url: https://merlos.org/my-new-tool/     # where the whole card links to
  image: /assets/products/my-new-tool.png  # OPTIONAL — see below
  tags: [iOS, Open source]     # OPTIONAL — a few short category chips
```

Rules of thumb:

* **Logo (preferred):** drop a square logo — PNG or SVG — into `assets/products/` and set `image`
  to its path. Keep logos reasonably small.
* **No logo? No problem.** Leave `image` out and the card automatically renders a clean colored
  tile with the product's first letter. Set an optional `color` field (e.g. `color: "#6546d7"`)
  to brand that tile; without it a site brand blue is used. Nothing breaks either way.
* **Order** the cards appear in the same order as the blocks, so place a new one where it belongs.
* **Done.** Rebuild the site and the card appears on `/products/`. No other file needs editing.

The page (`products.html`), its layout (`_layouts/products.html`) and the styling
(`_sass/_products.scss`) are all generated from the list above.

# Run locally

This site uses Jekyll through the `github-pages` gem. Its locked dependencies are old, so the most reliable way to run it on a current Linux distribution is a Docker container with Ruby 2.7.

Docker must be running, and your account must be allowed to access it. On Linux, grant that access once, then start a new shell:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

Run the development server:

```bash
./run-local.sh
```

Open <http://localhost:4000>. The browser reloads automatically when files change. Stop the server with `Ctrl+C`.

The script mounts this repository into a Ruby 2.7 container, installs the Bundler version pinned by `Gemfile.lock`, and uses the `jekyll-bundle-cache` Docker volume to retain installed gems between runs.

To generate the static site without starting a server, replace `jekyll serve --host 0.0.0.0 --livereload` with `jekyll build`. Jekyll writes the generated files to `_site/`, which is ignored by Git.

# Licenses

Contents/Articles: [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-nc-sa/4.0/).

Source code distributed under MIT License.
