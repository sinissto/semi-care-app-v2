# Semi Care – Website

Website for **Semi Care** ([semi-care.de](https://www.semi-care.de)), an outpatient home care service offering professional care at home, including peritoneal dialysis (CAPD), basic care, treatment care, domestic care and respite care.

The site is written in German, optimized for SEO (metadata, sitemap, robots.txt) and includes a contact form that delivers inquiries by email.

## Tech Stack

- [Next.js 16](https://nextjs.org) (App Router) + [React 19](https://react.dev) + TypeScript
- [Tailwind CSS 4](https://tailwindcss.com) + [shadcn/ui](https://ui.shadcn.com) (Radix UI)
- [react-hook-form](https://react-hook-form.com) for the contact form
- [Resend](https://resend.com) for sending email (Server Action)
- [Motion](https://motion.dev), [Swiper](https://swiperjs.com), [Lucide](https://lucide.dev) / React Icons
- [next-sitemap](https://github.com/iamvishnusankar/next-sitemap) for `sitemap.xml` and `robots.txt`
- Google Analytics (gtag)

## Pages

| Route                   | Description                      |
| ----------------------- | -------------------------------- |
| `/`                     | Home page                        |
| `/leistungen`           | Overview of all services         |
| `/leistungen/[service]` | Detail page for a single service |
| `/uber-uns`             | About us                         |
| `/fqa`                  | Frequently asked questions       |
| `/kontakt`              | Contact form                     |
| `/impressum`            | Legal notice (Impressum)         |

Redirects: `/about` → `/uber-uns`, `/contact` → `/kontakt`.

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm

### Installation

```bash
git clone https://github.com/sinissto/semi-care-app-v3.git
cd semi-care-app-v3
npm install
```

### Environment Variables

Create a `.env.local` file in the project root (it is not committed to the repository):

```env
# Resend API key for the contact form
RESEND_API_KEY=re_xxxxxxxxxxxx

# Recipient address for contact form submissions
TO_EMAIL=info@example.com

# Google Analytics measurement ID
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

> Without `RESEND_API_KEY`, sending the contact form will fail.

### Development Server

```bash
npm run dev
```

The site is then available at [http://localhost:3000](http://localhost:3000).

## Scripts

| Command         | Description                                                               |
| --------------- | ------------------------------------------------------------------------- |
| `npm run dev`   | Starts the development server (Webpack)                                   |
| `npm run build` | Creates a production build and then generates the sitemap via `postbuild` |
| `npm run start` | Starts the production server                                              |
| `npm run lint`  | Runs ESLint                                                               |

## Project Structure

```
├── actions/        # Server Actions (e.g. contact.ts – email sending via Resend)
├── app/            # Routes, layout, global styles (Next.js App Router)
├── assets/images/  # Images imported in code
├── components/     # React components (home, layout, services, contact, ui, …)
├── hooks/          # Custom hooks
├── lib/            # Utility functions
├── public/         # Static files (robots.txt, sitemap, images)
├── store/          # Context and content (services, menu)
├── next.config.ts          # Next.js configuration (headers, redirects)
└── next-sitemap.config.js  # Sitemap / robots.txt configuration
```

Service and navigation content is maintained centrally in `store/data.ts` and `store/menuData.ts`.

## Deployment

The easiest way to deploy is [Vercel](https://vercel.com/new). The environment variables listed above must be set in the project settings there. The production URL (`https://www.semi-care.de`) is configured in `app/layout.tsx` and `next-sitemap.config.js`.

## Notes

- `translation-review-summary.md` lists the English strings that still need to be reviewed and translated to German (marked with `TODO` comments in the code).
- The Resend sender is currently `onboarding@resend.dev`; use your own verified domain for production.

## License

All rights reserved. The source code, texts and images are the property of Semi Care.
