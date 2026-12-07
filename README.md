# UVAS Elections Website (Vercel)

This repository contains a modern, conversion-focused static website for UVAS elections, optimized for free hosting on Vercel.

## Project Files

- `index.html` - Page content, UI structure, and Vercel Analytics script.
- `styles.css` - Visual design, typography, grid layouts, and responsive queries.
- `archive/` - Folder containing previous design iterations (V1 and V2) for historical reference.
- `20250917_Meet the Firms_KE_*.jpg` - Official event photography used throughout the layout.

## 1) General Interest Sign-Up

The action section in `index.html` currently links to a faculty advisor’s email. Once the general-interest form is available, replace the email link with the form URL and update the button text. The form should collect email addresses in a list both advisors can access. Share the separate midyear officer application directly with invited students.

## 2) Edit Content Sections

- **Hero (`#top`)** introduces the society and explains when the new structure takes effect.
- **About (`#about`)** describes what students can do with the society.
- **Officer structure (`#roles`)** lists the executive committee and its responsibilities.

## 3) Analytics Integration

The website implements official Vercel Analytics for tracking visits. Because this is a static HTML site without a build framework, it uses a script tag injected directly into the `<head>` of `index.html`:
`<script defer src="/_vercel/insights/script.js"></script>`

You **do not** need to install any `npm` packages. Vercel automatically powers this script when the site is deployed.

## 4) Publish on Vercel

1. Log into your account at [Vercel.com](https://vercel.com).
2. Click **Add New Project**.
3. Import this GitHub repository (`uvas_elections_site`).
4. Leave all settings default (Framework preset: `Other`, Build Command: `None`).
5. Click **Deploy**.

Moving forward, simply running `git push` from your terminal will trigger Vercel to automatically rebuild and update your live URL within seconds!

## Notes

- The site is fully static (no backend/database required).
- The hero section uses `20250917_Meet the Firms_KE_0164.jpg` as the background natively mapped inside `styles.css`.
