# Mini Games Verse — Cloudflare Pages + GitHub Arcade CDN

## Setup (3 Simple Steps)
1. GitHub par ek naya **Public** repo banayein (jaise `arcade-cdn`) aur is ZIP ke saare files (`catalog.json`, `starter.json`, `categories.json`, `_headers`, `index.html`) root folder mein upload kar dein.
2. **Cloudflare Dashboard -> Workers & Pages -> Create -> Pages -> Connect to Git** par jaakar apna `arcade-cdn` repo select karein (Build command: blank, Output directory: `/`) aur **Save and Deploy** par click karein.
3. Deploy hone ke baad jo `https://xxxx.pages.dev` URL milega (ya apna custom subdomain), usse apne Blogger theme ke `ARCADE_CDN_URL` mein paste kar dein.
