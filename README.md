# Rajputana Maharashtra — Community Platform

> एकता · शौर्य · गौरव — Unity · Valor · Glory

A community platform concept for the Rajput community in Maharashtra, India.

> **Upload status:** This repository currently contains the README and configuration files shared for publication. The application source code and `scripts/seed.js` were not included, so the app cannot be run or deployed from this repository yet.

## Planned features

- NextAuth credentials authentication and role-based access
- Member profiles, district pages, events, heritage articles, and gallery
- Moderated user submissions and in-app notifications
- MongoDB/Mongoose data storage and Cloudinary image uploads
- Responsive design with a royal black, maroon, and gold theme

## Setup

Requires Node.js 18+, MongoDB, and (for image uploads) Cloudinary.

```bash
npm install
cp .env.example .env.local
npm run dev
```

Set the environment values in `.env.local` before running the application. Use a unique, strong `ADMIN_PASSWORD` and generate a random `NEXTAUTH_SECRET` (for example, `openssl rand -base64 32`). Never commit `.env.local` or real credentials.

The full application source and seed script still need to be added before the setup commands can run successfully.

## Deploying and domain ownership

This project uses Next.js server features, MongoDB, and NextAuth; GitHub Pages alone cannot host the full application. Deploy it to a Next.js-capable host such as Vercel, then configure the custom domain with that host. Creating this public GitHub repository does **not** register or verify a domain. GitHub account domain verification requires DNS changes for a domain you own.

## Contributors

- [ADITYASINGHTHAKUR09](https://github.com/ADITYASINGHTHAKUR09)
- [Nilesh Rajput](https://github.com/itsnilesh1)

Nilesh is credited as a co-author on this update. A repository collaborator invitation requires a separate permission change.

## License

MIT License — © 2025 Rajputana Maharashtra
