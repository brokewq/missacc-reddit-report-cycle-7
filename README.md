# Missacc Reddit report, Cycle 07

`index.html` is the whole site. Images, fonts, logos, styles, script and the sentiment audit data are all inside it, so there is nothing to build or install and no other files to upload.

## To host

1. Upload `index.html` to the root of the site or folder, on any static host.
2. Serve it over HTTPS.
3. Turn on gzip or brotli compression. The file is about 1.8 MB, mostly the seven full-quality screenshots.

## Privacy

This is a client report and must not be public.

- Put it behind a password or an access rule (Cloudflare Access, or Netlify or Vercel password protection).
- Keep the source repo private.
- The page already asks search engines not to index it. If you control headers, also send:

      X-Robots-Tag: noindex, nofollow
      Referrer-Policy: no-referrer

- If you use a Content-Security-Policy, allow `data:` for images and fonts, and inline styles and scripts.

## Check after it goes live

- The seven post screenshots show, and clicking one enlarges it.
- The post titles, the "See our comment" links and all 13 comment rows open Reddit.
- Both "Read them" buttons open the sentiment audit, the tabs switch, and Escape closes it.
- "Open M81 Studio" opens https://app.m81.in.
- The page looks right on a phone.
