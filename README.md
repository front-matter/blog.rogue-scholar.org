# blog.rogue-scholar.org

The blog of [Rogue Scholar](https://rogue-scholar.org), built with [Hugo](https://gohugo.io/), the [Hextra](https://imfing.github.io/hextra/) theme, and [goldmark-citeproc](https://github.com/front-matter/goldmark-citeproc) for citations. The setup follows [homepageable](https://github.com/front-matter/homepageable), the site of Front Matter.

## Local development

Requirements: Go (Hextra is a Hugo module; Go downloads the 1.27 toolchain that goldmark-citeproc needs), [Git LFS](https://git-lfs.com) (run `git lfs install` before cloning, for the images in `content/`), and the [Tailwind CSS standalone CLI](https://tailwindcss.com/blog/standalone-cli) v4 as `tailwindcss` on your `PATH`. No Node.js is needed.

```bash
make serve   # http://localhost:1313, with drafts; reloads on changes
make build   # production build in public/
```

Use these instead of running `hugo` directly: stock Hugo doesn't render citations, and the build stops with an error at posts that have them. The first run builds Hugo with goldmark-citeproc into `.bin/`.

## Writing posts

```bash
make post NAME=my-post
```

creates the draft `content/posts/my-post/index.md` with a new DOI, published at `/posts/my-post/` once `draft` is `false`. The DOI is only generated, not registered; `DOI_PREFIX` in the `Makefile` sets its prefix. Images go in the same directory, and `image` in the front matter names the cover. `imageAlt` describes it, and `imageCaption` (Markdown) is shown below it, with its title, source and license.

Cite with [Pandoc's syntax](https://pandoc.org/MANUAL.html#citations), such as `[@fennerRogueScholarArchive2023b]`. The keys are those of the Zotero library in `assets/bibliography/zotero.json`. To export it again from the running Zotero app:

```bash
make bibliography
```

The bibliography, style (APA) and heading for all posts are set in `content/posts/_index.md`. A post can override them.

## Comments

Replies on Mastodon are shown as comments below a post. The workflow below does this for new posts. By hand: publish the post, share it from [@rogue_scholar@wisskomm.social](https://wisskomm.social/@rogue_scholar), then add the number at the end of the Mastodon post's address to the front matter:

```yaml
comments:
  id: "115009169485329450"
```

`host` and `username` can be added for a post shared from another account; the defaults are in `hugo.yaml`. The visitor's browser loads the replies from the Mastodon server when they press the button (`assets/js/comments.js`), at most 60 of them. They are moderated on Mastodon, and are not part of the feed.

## Sharing on Mastodon

`.github/workflows/mastodon.yaml` shares new posts from [@rogue_scholar@wisskomm.social](https://wisskomm.social/@rogue_scholar) every hour, with `scripts/share_on_mastodon.py`. It takes posts of the last 14 days that are online and whose DOI is registered, one per run, and posts the title, summary and DOI. It then adds `comments.id` to the post on `main`, which turns on comments, and publishes the site again. Run `git pull` before the next push.

A post shared by hand is only linked, not shared again. In the front matter, `mastodon: false` skips a post, and `mastodon: "Some text"` replaces the title and summary.

One-time setup:

1. In the Mastodon account, create an application under Preferences → Development with only the scopes `profile` and `write:statuses`.
2. Save its access token as the repository secret `MASTODON_TOKEN` (Settings → Secrets and variables → Actions).
3. Until the repository variable `MASTODON_SHARE` is `true`, the workflow only logs what it would share. `make mastodon` does the same locally.

`make test` runs the tests of the script.

## Feed

The blog has a [JSON Feed](https://jsonfeed.org/version/1.1) at `/feed.json`, with the full text of all posts (`layouts/home.jsonfeed.json`). The `id` of a post is its DOI.

## Deployment

`.github/workflows/pages.yaml` publishes the site to [GitHub Pages](https://docs.github.com/en/pages) at <https://blog.rogue-scholar.org/> on every push to `main`, and when started by hand from the Actions tab. It downloads Hugo with goldmark-citeproc from the [releases of goldmark-citeproc](https://github.com/front-matter/goldmark-citeproc/releases). It caches the images in `content/`, because Git LFS downloads count towards a monthly quota.

One-time setup:

1. Turn on Pages for the repository: Settings → Pages → Source: GitHub Actions.
2. Add the DNS record `blog.rogue-scholar.org` with a `CNAME` to `front-matter.github.io.` The DNS records for rogue-scholar.org are managed in the `configurable` repository (`hetzner/rogue-scholar.tf`).
3. Set the custom domain to `blog.rogue-scholar.org` in Settings → Pages, and turn on Enforce HTTPS once the certificate is issued.

To update goldmark-citeproc, set `GOLDMARK_CITEPROC_VERSION` in the workflow, and `HUGO_CITEPROC_SHA256` to the checksum in the release's `checksums.txt`.
