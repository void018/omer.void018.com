# Omer Khalid: portfolio

A one-page site for omer.void018.com, in plain HTML and CSS. There is no build step: open `index.html` in a browser to see it.

```
index.html           all the text
assets/site.css      styles; the colors are in :root at the top
assets/nunito.woff2     the font (Nunito, SIL Open Font License), with its license
images/og-image.png  link preview image (1200x630)
```

## Publishing

On GitHub Pages, enter `omer.void018.com` as the custom domain, then add a CNAME record for `omer` in Cloudflare that points to `<account>.github.io`. The `CNAME` file and the link preview tags already use this address.
