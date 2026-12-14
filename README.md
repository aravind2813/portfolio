# Portfolio

Personal portfolio of Aravind M, a full stack engineer based in Chennai.

Live: https://portfolio-aravind-28.vercel.app

## Stack

React 19, TypeScript, Vite, Tailwind CSS v4. Deployed on Vercel.

## Run locally

```bash
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run lint`, `npm run format`.

## Contact form

The terminal in the contact section posts messages to a [Formspree](https://formspree.io) form. The endpoint is set in `.env`:

```
VITE_CONTACT_ENDPOINT=https://formspree.io/f/<form-id>
```

The value is public by design. Restrict the form to the site's domain in the Formspree settings.

## Content

Text and links live in `src/data/`. Update the resume by replacing `public/Aravind_M_Resume.pdf`.
