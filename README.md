# Sree Vishnu — Resume Website

A responsive, animated professional portfolio and resume site for Sarangapani Sree Vishnu.

## Certification placeholders

The Certifications section contains editable cards with a preview iframe, credential title, issuer/year text, and an external credential link. Replace the placeholder iframe's `srcdoc` with the certificate provider's permitted embed URL, for example:

```html
<iframe title="AWS certification preview" src="YOUR_EMBED_URL" loading="lazy"></iframe>
```

Update each card's title, issuer/year, and `href` to the real credential URL. Some providers disallow iframe embedding; in that case keep the external credential link and use a hosted image or provider-approved embed.

## Deploy with GitHub Pages

In repository Settings → Pages, select **Deploy from a branch**, choose `main`, and set the folder to `/ (root)`.
