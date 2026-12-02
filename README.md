# i18nShaman App

Frontend for **i18nShaman** — a translation management workspace for developers.
Translation keys are organized as a tree (folders → components → keys), with
multiple languages per project, tags, search, JSON import, and export to
JSON, Android XML and Apple `.strings`.

The API lives in a separate repository: `i18n-shaman-api` — start it first
(its README has a one-command local setup with Docker).

**Stack:** React 19 · Vite · Redux Toolkit · React Router · i18next.

## Quick start (local)

```sh
npm install
echo "VITE_API_URL=http://localhost:4000" > .env
npm run dev
```

The app runs at http://localhost:5173. The API's `FRONTEND_URL` must match
this origin for CORS and email links to work.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Type-check and production build |
| `npm run lint` | Lint |
| `npm run preview` | Preview the production build |
| `npm run tracking:dev` | Run the tracking worker locally (Wrangler) |
| `npm run tracking:deploy` | Deploy the tracking worker |

## Product tracking

Product events go to the API, which forwards sanitized events to a Cloudflare
Worker. See [`workers/tracking/README.md`](workers/tracking/README.md).

## Notes

- `src/pages/Storybook` is an internal layout reference page, not dead code.

## Fonts

- Roboto is bundled under its open-source license (Apache 2.0).
- Helvetica Neue is not bundled: it is used only when installed on the user's
  system, with the system UI font as the fallback.

## License

Copyright (C) 2024–2026 Farid Sakhizad.

i18nShaman is free software: you can redistribute it and/or modify it under the
terms of the GNU Affero General Public License, version 3, as published by the
Free Software Foundation. See [`LICENSE`](LICENSE).

If you run a modified version of i18nShaman as a network service, the AGPL
requires you to make the source of your modified version available to its users.

For commercial licensing outside the terms of the AGPL, contact the author.
