# LinkedIn outreach dashboard

A one-page dashboard for the three LinkedIn outreach streams: Delhi & Bengaluru, tennis & sport, and Bay Area.

The page is encrypted. This repository holds only ciphertext, the WebCrypto code that opens it, and the rendering code. Nothing readable is served without the password. That is deliberate: the underlying data names real people, so the published page carries it encrypted rather than in the clear.

- `index.html` is generated. Do not edit it by hand.
- The data and the generator live in the private repository `ManinderSingh06/linkedin-outreach`.
- GitHub Pages serves `index.html` from the root of `main`.

There are no external requests: no fonts, no CDNs, no analytics. Search engines are asked not to index it.
