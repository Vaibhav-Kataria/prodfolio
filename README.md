# Product portfolio
A single-page Vite / React portfolio with Tailwind CSS, Framer Motion and Lucide icons.

## Run locally
Use Node.js 20.19+ or 22.12+. Run `npm install`, then `npm run dev`. Use `npm run build` to generate `dist/` and `npm run preview` to preview it.

## Personalize
- Replace `public/images/portrait.png` with your transparent PNG portrait (the supplied image is a silhouette placeholder).
- Edit `src/data/portfolio.json`: name, intro, photo, links, email and all showcase items. The example.com detail links and social homepages are placeholders; replace them before publishing. Empty social URLs are hidden. Dates use YYYY-MM-DD. Items sort newest first; the newest untagged item gets Latest. Local thumbnail illustrations are included; external image URLs also work.
- Get a free access key from https://web3forms.com/ and paste it into `contact.web3formsKey`. This is a public client-side access key, not a private server secret. Configure the destination email in Web3Forms. Without a key the form is disabled and the email link remains available. Test a real submission before launch.

## Deploy
Push this folder to GitHub, import the repository in Vercel, choose Vite, and deploy. Build command: `npm run build`; output directory: `dist`. No environment variables or custom routing are required. The included vercel.json makes the build settings explicit.
