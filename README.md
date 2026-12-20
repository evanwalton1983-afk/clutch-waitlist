# Swipova Waitlist

Landing page and email waitlist for **Swipova**, a credit-card optimizer that picks the best card in your wallet for every store, stacks portal and card-linked offers, and ranks recommendations by your return — never by affiliate payouts. No bank logins, ever.

## Stack

- Single-file `index.html`, no build step, no external dependencies
- Waitlist signups via [Netlify Forms](https://docs.netlify.com/forms/setup/) (form name `waitlist`, honeypot spam protection)
- Hosted on Netlify, auto-deployed from this repo's `main` branch

## Deploy

Push to `main`. Netlify publishes the repo root as-is.

Form submissions appear in the Netlify dashboard under **Forms → waitlist**. Enable email notifications there (Forms → Settings → Form notifications) to get pinged on each signup.

## Status

Swipova is in development. No launch date or pricing set yet. Renamed from the working name Clutch on 2026-12-19 (another app owns that name in this category).
