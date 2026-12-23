# E-Commerce Storefront

A multi-language storefront built on the Next.js App Router: browse products by category and brand, add them to a cart, place orders and manage a profile behind authentication.

<!-- Add the live demo link here after redeploying. Do not publish a dead URL. -->
<!-- Add 1-2 screenshots here: docs/products.png, docs/cart.png -->

## Features

- Product catalogue with category and brand browsing
- Cart and checkout flow
- Orders and order history
- Authentication with NextAuth (`src/auth.ts`), with route protection in `src/middleware.ts`
- Localized routing with next-intl (`src/app/[locale]`, `src/i18n`, `src/messages`)
- Forms validated with react-hook-form and Zod
- UI built on Radix primitives and Tailwind CSS, with a light/dark theme toggle
- Toast feedback on API results

## Tech stack

Next.js (App Router), TypeScript, Tailwind CSS, Radix UI, NextAuth, next-intl, axios, react-hook-form, Zod, react-hot-toast.

## Run locally

```bash
npm install
npm run dev
```

Add a `.env.local` with the auth secret and the API base URL the app expects before starting. The repo does not ship an example env file yet; adding `.env.example` with the variable names only (no values) would make this step easier for anyone cloning it.

## Structure

```
src/app/(pages)/   allorders, brands, cart, catigories, login, orders, products, profile, register
src/app/[locale]/  localized routes
src/app/api/       route handlers
src/services/      API services
src/i18n/          locale config and messages
src/auth.ts        NextAuth config
src/middleware.ts  route protection
```
