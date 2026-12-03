# PixelSpace website

Static public site for PixelSpace: product overview, privacy policy, and support.
This repository is separate from the iOS app source.

## Local preview

```bash
python3 -m http.server 8080 --directory site
```

## Publishing

The GitHub Actions workflow deploys `site/` to GitHub Pages on pushes to `main`.
After creating a GitHub repository for this directory, choose **Settings → Pages
→ Build and deployment → GitHub Actions**. Verify the public URLs before using
them in App Store Connect. For a repository named `pixelspace-site` owned by
`ASorochan`, they would be:

- `https://asorochan.github.io/pixelspace-site/`
- `https://asorochan.github.io/pixelspace-site/privacy/`
- `https://asorochan.github.io/pixelspace-site/support/`

The support email is the same address used by Math Notebook. Update all
`mailto:` links if PixelSpace should use a different address.
