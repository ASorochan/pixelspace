# PixelSpace website

Static public site for PixelSpace: product overview, privacy policy, and support.
This repository is separate from the iOS app source.

## Local preview

```bash
python3 -m http.server 8080 --directory site
```

## Publishing

The GitHub Actions workflow deploys `site/` to GitHub Pages on pushes to `main`.
In `ASorochan/pixelspace`, choose **Settings → Pages → Build and deployment →
GitHub Actions**. Verify the public URLs before using them in App Store Connect.
The expected URLs are:

- `https://asorochan.github.io/pixelspace/`
- `https://asorochan.github.io/pixelspace/privacy/`
- `https://asorochan.github.io/pixelspace/support/`

The support email is the same address used by Math Notebook. Update all
`mailto:` links if PixelSpace should use a different address.
