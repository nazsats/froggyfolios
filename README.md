# Froggyfolios

A Next.js registration and eligibility checker for Bitcoin Ordinals with social sign-in and Supabase.

The [registration form](app/form) collects an entry. The [checker](app/checker) calls the [eligibility route](app/api/checkWhitelist/route.ts) to look up its status. Social authentication is implemented in [the auth routes](app/api/auth).

## Local development

Configure an isolated Supabase project and a development OAuth app before testing registration. Use synthetic submissions.

```sh
npm ci
npm run dev
```

Open [the local app](http://localhost:3000). Run `npm run build` to check the production build.
