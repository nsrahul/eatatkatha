# Katha Restaurant Website

The complete website for Katha — a contemporary Kerala restaurant where every
plate has a story.

## What is included

- Responsive restaurant landing page
- Searchable, categorized food menu
- Smooth motion and mobile-friendly design
- WhatsApp reviews and reservation requests
- Reservation backup storage using Cloudflare D1
- Katha logo, food imagery, and social-sharing artwork

## Run locally

Install [Node.js 22 or newer](https://nodejs.org/) and
[pnpm](https://pnpm.io/), then run:

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000` in your browser.

To verify the production build:

```bash
pnpm build
```

## Main files to edit

- `app/page.tsx` — restaurant text, menu categories, contact links, and page sections
- `app/globals.css` — colors, layout, animations, and responsive design
- `app/layout.tsx` — page title, description, and social-sharing settings
- `public/` — logo, hero image, favicon, and social image
- `app/api/reservations/route.ts` — reservation backup endpoint
- `db/schema.ts` — reservation database structure

## Upload to GitHub

1. Create a new empty repository on GitHub.
2. Extract the downloaded project folder.
3. Upload all extracted files and folders to the repository.
4. Commit the files to the `main` branch.

Developers can instead use Git:

```bash
git init
git add .
git commit -m "Add Katha restaurant website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Deployment note

GitHub stores and versions the code. GitHub Pages cannot run this project's
reservation API or database because those features require a server runtime.
Keep the current Sites deployment for the complete working website, or deploy
the repository to a compatible Cloudflare Workers environment.

## Contact details used by the site

- WhatsApp: `+91 91888 70927`
- Email: `eatatkatha@gmail.com`
- Instagram: `@eat_at_katha`
