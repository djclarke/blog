# blog.dcdconsulting.ca

Source for the DCD Consulting blog, built with Jekyll and published by GitHub Pages.

## Writing a post

1. Add a Markdown file to `_posts/` named `YYYY-MM-DD-short-title.md`.
2. Start it with front matter:

   ```yaml
   ---
   title: "Your title"
   description: "One-sentence summary shown in the post list and link previews."
   tags: [jpa, eclipselink]
   ---
   ```

3. Write the post in Markdown. Fenced code blocks get syntax highlighting, for example ```` ```java ````.
4. Commit to `main`. GitHub Pages rebuilds the site in about a minute.

Work in progress goes in `_drafts/` (no date in the file name). Drafts are not published.

You can also edit and commit posts in the browser: open `_posts/` on GitHub and choose **Add file > Create new file**.

## Previewing locally (optional)

```sh
bundle install
bundle exec jekyll serve --drafts
```

Then open http://localhost:4000.

## Setup notes

- Custom domain: `CNAME` file holds `blog.dcdconsulting.ca`. DNS at Rebel: CNAME `blog` -> `djclarke.github.io`.
- HTTPS certificate is issued by Let's Encrypt, which the domain's CAA records allow.
- Branding: navy `#1F3864`, teal `#1A9E8F`, Inter. Logos in `assets/img/`.
- Analytics: the cookie banner and Google Tag Manager come from the main site's `assets/js/consent.js` (repository `djclarke/dcd-website`). Google Analytics runs only after a visitor accepts. Cloudflare Web Analytics counts page views without cookies, through the main site's `assets/js/blog-count.js`, which leaves out DCD's own visits; its numbers are in the Cloudflare account under Web analytics, `blog.dcdconsulting.ca`.
