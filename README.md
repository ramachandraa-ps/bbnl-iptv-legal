# BBNL IPTV — Legal & Privacy Site

Static HTML site that hosts the **Privacy Policy**, **Terms of Service**, and **Contact** pages for the BBNL IPTV LG webOS Smart TV app (App ID `com.bbnl.iptv`). Built to be deployed to Vercel and linked from the LG Seller Lounge app submission.

## Files

```
bbnl-iptv-legal/
├── index.html      Landing page (links to all sub-pages)
├── privacy.html    Full Privacy Policy
├── terms.html      Terms of Service
├── contact.html    Support & data-request contact info
├── style.css       Shared styling
└── README.md       This file
```

No build step. Plain HTML + CSS — open `index.html` directly in any browser to preview.

## Before deploying — TODOs

Fill in real values where placeholders exist:

- `contact.html` — replace placeholder phone `+91-XXX-XXX-XXXX` and the `[Street Address] / [City, State, PIN]` block with actual BBNL business contact.
- Verify `support@bbnl.in` and `privacy@bbnl.in` are real, monitored mailboxes (or change to whatever BBNL uses).
- Privacy and Terms refer to BBNL legal entity name; if the official name is different (e.g., "BBNL Networks Pvt. Ltd."), update wording in `privacy.html` and `terms.html`.

## Deploy to Vercel

### Option A — drag & drop (fastest)

1. Open https://vercel.com/new
2. Drag the entire `bbnl-iptv-legal` folder onto the upload zone.
3. Vercel auto-detects "Other" / static — click **Deploy**.
4. Copy the production URL (something like `https://bbnl-iptv-legal.vercel.app`).

### Option B — Vercel CLI

```bash
cd "D:/Sparks Projects/bbnl-iptv-legal"
npx vercel --prod
```

Follow the prompts. Vercel will give you a deployment URL.

## URLs to paste in LG Seller Lounge

After deployment (assume domain is `https://bbnl-iptv-legal.vercel.app`):

| LG field | URL to paste |
|---|---|
| **Privacy Policy URL** | `https://bbnl-iptv-legal.vercel.app/privacy.html` |
| **Contact Seller (URL)** | `https://bbnl-iptv-legal.vercel.app/contact.html` *or* `https://bbnl-iptv-legal.vercel.app` |
| **Terms** (if asked) | `https://bbnl-iptv-legal.vercel.app/terms.html` |

LG validates the URL is reachable during submission, so deploy first, then paste.

## Custom domain (optional)

For a more professional look, attach `legal.bbnl.in` (or similar) in Vercel → Project Settings → Domains.
