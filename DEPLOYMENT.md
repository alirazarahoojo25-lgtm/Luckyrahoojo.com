# Lucky Rahoojo — Deployment Guide (`luckyrahoojo.com`)

## 1. Build the production bundle

```bash
npm install
npm run build
```

The complete website is generated in `dist/`, including a self-contained `dist/index.html`, optimized visual assets, `CNAME`, `_redirects`, `robots.txt`, and `sitemap.xml`.

## 2. Deploy to a static host

**Vercel (recommended)**
- Import the repository, framework preset: **Vite**, build command `npm run build`, output directory `dist`.
- The included `vercel.json` adds clean URLs and security headers.

**Netlify**
- Drag and drop the `dist/` folder into Netlify Drop, or connect the repository with build command `npm run build` and publish directory `dist`.
- The included `netlify.toml` and `public/_redirects` handle routing and headers.

**Cloudflare Pages**
- Connect the repository with build command `npm run build` and output directory `dist`.

## 3. Connect `luckyrahoojo.com`

In your domain registrar's DNS settings add:

| Type  | Name | Value (Vercel)           |
| ----- | ---- | ------------------------ |
| A     | @    | 76.76.21.21              |
| CNAME | www  | cname.vercel-dns.com     |

For Netlify, use `A @ → 75.2.60.5` and `CNAME www → <your-site>.netlify.app`.
For Cloudflare Pages, use `CNAME @ → <your-project>.pages.dev`.

Enable automatic HTTPS/SSL in the hosting dashboard. propagation usually takes 15–60 minutes.

## 4. First-time admin setup

1. Open `https://luckyrahoojo.com/#admin` (or click **Admin** in the navigation).
2. Create a private passcode (minimum 6 characters) — it is stored as a salted PBKDF2-SHA256 hash in the browser's IndexedDB database.
3. Replace the starter memories, photos, certificates, and links with your real content.
4. Use **Publishing & SEO → Download Full Backup** to keep a portable JSON copy of all content and uploaded images.

## Notes on data storage

This site is a static, fast-loading portfolio with a persistent browser IndexedDB content management system. Content and uploaded images persist on the admin device. To add live multi-device synchronization later, connect a hosted database such as Supabase and point `src/lib/db.ts` at it.
