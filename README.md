# Talent Search MVP A (Vercel-ready)

- React + Vite + Tailwind
- CSV/XLSX upload & parse in **browser**
- Optional **server upload** to Vercel Blob with **public links**
- Admin dashboard protected by env var

## Quick Start (Vercel)
1. Push this to GitHub as `talent-search-mvpA`.
2. In Vercel → New Project → import the repo.
3. **Environment Variables**:
   - `ADMIN_PASSWORD` → your password
   - *(optional)* `BLOB_READ_WRITE_TOKEN` → create in Vercel (Storage → Blob) to enable server uploads
4. Deploy.

## Local Dev
```bash
npm install
npm run dev
```

> Server upload endpoints run on Vercel. On localhost, they return placeholders.

## Pretty file links
`/files/<filename>` rewrites to a serverless function which redirects to the public Blob URL.

## Sample data
See `/samples/sample-data.csv` (open in Excel if needed).
