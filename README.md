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

The terminal in the contact section posts messages to a [Formspree](https://formspree.io) form. Copy `.env.example` to `.env` and set your own form endpoint:

```
VITE_CONTACT_ENDPOINT=https://formspree.io/f/your-form-id
```

On Vercel, set the same variable under Settings → Environment Variables. Restrict the form to the site's domain in the Formspree settings.

## Content

Text and links live in `src/data/`. Update the resume by replacing `public/Aravind_M_Resume.pdf`.
