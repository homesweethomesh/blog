# Smart Home Journal

A plain Hugo blog. You write Markdown, push to GitHub, and the site publishes itself.
Posts usually arrive from the WhatsApp bot (`homesweethome-bot`), which commits them here.

## One-time setup

1. **Install Hugo** (WSL/Linux): download the latest `hugo_*_linux-amd64.deb` from
   https://github.com/gohugoio/hugo/releases and run `sudo dpkg -i hugo_*_linux-amd64.deb`.
   Skip `apt install hugo`, because Ubuntu's package is usually outdated.
   The standard edition is enough: no Sass, no Node.
2. **Create the repo**
   ```sh
   git init -b main
   git add .
   git commit -m "Initial skeleton"
   git remote add origin git@github.com:<you>/<repo>.git
   git push -u origin main
   ```
3. **Turn on Pages:** in the repo, go to Settings → Pages → Source and choose **GitHub Actions**.
   From then on, every push to `main` publishes the site.

## Post folders: `bit-N`

Every post lives in `content/posts/bit-N/`, where `N` is the post number, starting at `bit-0`:

```
content/posts/bit-0/index.es.md   # Spanish
content/posts/bit-0/index.md      # English
content/posts/bit-0/photo-123.jpg  # photos, same folder
```

- The folder name is the URL (`/posts/bit-0/` and `/es/posts/bit-0/`), so it is a code, never the title:
  the same in both languages, and it does not change if the title does.
- `N` is one more than the highest number in use. Numbers are not reused once a post has been
  approved, even if it is deleted later, so an old link never shows a different post.
- The bot picks the number by itself (`nextSlug` in its `src/db.ts`). For a post written by hand,
  use the next free number.
- Never rename a post folder by hand without also updating the bot's database
  (`drafts.slug`), or the bot will not find the post to edit, publish or delete it.

## Writing by hand

```sh
hugo new content posts/bit-3/index.md   # new draft from the template (then add index.es.md)
hugo server -D                          # live preview at http://localhost:1313 (-D includes drafts)
```

- Put the photos for a post in its folder and link them by file name: `![alt](photo-123.jpg)`.
- Set `draft: false` when a post is ready, then commit and push.
- **categories** = one renovation phase (`planning`, `demolition`, `first-fix`, `second-fix`,
  `living-with-it`), **tags** = rooms and tech, **series** = multi-part builds. Optional: `zone`.
- `detail.svg` is the post's main image: shown as "DETALLE 1" beside the post and on the home card.
  The bot draws it again every time it commits the post, new or edited (wordless line art, in
  the style of `bit-0`), so a drawing replaced by hand lasts until the next edit. Deleting a post
  removes its whole folder: text, photos and drawing. Photos are never the main image: they only
  appear in the text, where the post places them.
  A `> quote` (or the `note` shortcode) becomes a yellow "NOTA DE OBRA".

The template's section headings (problem, what I did, what went wrong, cost, WAF verdict) are only prompts.
Delete whatever doesn't fit a post.

## Theme and texts

The theme is custom, in `themes/blueprint/` (no submodules). Only posts are content; every other text
on the site (home headline and intro, menu, description, labels) is in
`themes/blueprint/i18n/es.toml` and `themes/blueprint/i18n/en.toml`.

Link previews use `themes/blueprint/static/og-en.png` and `og-es.png` (1200x630) for every page. The two PNGs have the home
headline and tagline drawn in, so regenerate them if those texts change in the i18n files.
