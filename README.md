# Frosty website

The public product page for Frosty (beta). Plain HTML, no build step: `index.html` plus `assets/`.

## Preview locally

    python3 -m http.server 8000

then open http://localhost:8000.

## Publish with GitHub Pages

1. Settings › General › Danger Zone › Change visibility › Public (free Pages needs a public repo).
2. Settings › Pages › Build and deployment › Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)`.
3. The site appears at https://manimanimani2026.github.io/frosty-site/ within a minute or two.

## Custom domain

Safe on this repo: it only changes this site's address. (Don't set a custom domain on `frosty-firmware-updates` or on a
`manimanimani2026.github.io` user site: installed bridges fetch updates from that github.io address.)

1. At the registrar: `A` records for the bare domain to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153,
   and a `CNAME` from `www` to `manimanimani2026.github.io`.
2. Settings › Pages › Custom domain: enter the domain, then tick *Enforce HTTPS* once the certificate is issued.

## Still to do

- The beta signup form isn't connected yet (it shows "Signups open soon"). Point it at a signup service.
- Check the product claims before launch: no account and no cloud, plugging into the unit's port, Matter with Siri and
  Google Home, the 13.6 mm height.
