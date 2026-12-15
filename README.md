# structora_hub
Structora Hub – construction &amp; consultancy website, Tirupati. WhatsApp + call lead form. Pure HTML/CSS/JS.

# Structora Hub

**Your Dream Home – Our Responsibility**

Lead-generation website for **Structora Hub – Building Constructions & Consultancy**, serving Tirupati, Renigunta, Chandragiri, Srikalahasti and nearby areas. Written in Telugu + English. Built to bring in WhatsApp chats, phone calls, site visits and free budget-estimation requests.

## Features

- Single-file site: pure HTML, CSS and JavaScript. No frameworks, no build step.
- Photos and logo are embedded in `index.html`, so there is no images folder to manage.
- Sections: Hero, Why Choose Us, Services, Construction Process, Project Showcase, Trust, Free Estimation Offer, Lead Form, Contact.
- Two contacts (Harsha and Subbu Reddy), each with **Call** and **WhatsApp** buttons. Top bar, mobile bottom bar, floating buttons, contact cards and footer all have them.
- Lead form with validation (Indian mobile: `/^[6-9]\d{9}$/`).
- Contact preference: WhatsApp, Phone Call or Both. Each opens the right flow and always shows a fallback, so there is no dead end.
- WhatsApp lead message is pre-filled, and the last lead is saved in the browser (`localStorage` key `structora_last_lead`).
- Mobile first, with sticky bottom bar and floating buttons.
- SEO: title, description, keywords, Open Graph, Twitter Card, canonical URL, LocalBusiness and GeneralContractor schema.
- Accessible: semantic HTML, ARIA labels, keyboard navigation, focus states, reduced-motion support.

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete website |
| `og.jpg` | Preview image shown when the link is shared on WhatsApp and social media |

## Run locally

Open `index.html` in any browser. No install needed.

## Deploy (free)

**GitHub Pages**
1. Repo **Settings → Pages**.
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Save. The site is live in about a minute.

**Cloudflare Pages**
1. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
2. Select this repo. Leave the build command empty and the output directory as `/`.
3. Deploy.

> Vercel's free Hobby plan is for non-commercial use only. For a business site, use Cloudflare Pages or GitHub Pages, or Vercel Pro.

## Receive leads by email (Web3Forms, free)

The form sends every enquiry straight from the website to your email. If sending fails, the visitor still gets WhatsApp and call options.

1. Go to [web3forms.com](https://web3forms.com), enter the email that should receive leads, and copy the access key from the email they send. The free plan allows 250 submissions a month.
2. In `index.html`, find `PASTE_YOUR_WEB3FORMS_ACCESS_KEY` and replace it with your key. The key is public by design, so it is safe in the page.
3. Commit the change and submit a test enquiry.

## Customize

- **Phone numbers:** search `7097797771` and `9493537783` in `index.html` and replace them. They appear in links (`tel:` and `wa.me`) and in the page schema.
- **Domain:** after deploying, find-and-replace `structora-hub.pages.dev` with your real link. It is used in the canonical link, share tags and schema.
- **Text:** edit the HTML directly. Telugu lines use the `.te` class.
- **Colors:** change the variables at the top of the `<style>` block (`--navy`, `--gold`, `--sand`).

## Contact

| Name | Call | WhatsApp |
|---|---|---|
| Harsha | [7097797771](tel:+917097797771) | [Chat](https://wa.me/917097797771) |
| Subbu Reddy | [9493537783](tel:+919493537783) | [Chat](https://wa.me/919493537783) |

Tirupati & surrounding areas only.

## License

© Structora Hub. All rights reserved.
