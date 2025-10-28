# KD Homes — Static Site

This repo contains the one-page website for **KD Homes**.

## 🚀 Publish via GitHub Pages (free)
1. Sign in to GitHub (user: **dima-nz**).
2. Create a new repo named **kd-homes** (Public).
3. Upload `index.html` and `logo.jpg` to the repo root.
4. Go to **Settings → Pages** → *Build and deployment*:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `/ (root)`
5. Save: your site will be live at  
   **https://dima-nz.github.io/kd-homes/**

## 📨 Contact Form (GitHub Pages)
GitHub Pages is static hosting. To deliver messages from your form, use **Formspree** (free tier):
- Create an endpoint at https://formspree.io/
- Replace `YOUR_FORMSPREE_ID` in the form action in `index.html`
- Set delivery to **kdhomeslimited@gmail.com**

> Alternative: If you host the site on **Netlify** instead, switch the form to Netlify Forms (already supported if you add their attributes).

### Netlify version (optional)
Replace the form with:
```html
<form name="contact" method="POST" data-netlify="true" netlify netlify-honeypot="bot-field">
  <input type="hidden" name="form-name" value="contact">
  <!-- fields... -->
</form>
```
Then drag-and-drop the folder to https://app.netlify.com/drop

## ⭐ Google Reviews
- **Read reviews** button is already wired to your short link:
  https://share.google/rBGb3TKkZrl93Ia0d
- **Write a review** direct link uses your **Place ID**:
  `https://search.google.com/local/writereview?placeid=PLACE_ID_HERE`

Find your Place ID:
- Use Google’s Place ID Finder: https://developers.google.com/maps/documentation/javascript/examples/places-placeid-finder
- Or share your full Google Maps listing URL and extract the `ChIJ...` style ID.

Replace `PLACE_ID_HERE` in `index.html`.

## 🗺️ Optional Map Embed
If you want the embedded map:
- Create a free Google Maps Embed API key
- Replace `YOUR_API_KEY` in the iframe src

## 🖼️ Gallery
The gallery shows sample placeholder images from picsum.photos.
Swap each `src` with your real before/after job photos (JPG/PNG). Keep similar dimensions for best layout.

## ✍️ Edit text
Open `index.html` and update any copy. It’s a single file.

## 🔒 Custom domain (optional)
1. In **Settings → Pages**, set a custom domain (e.g., `www.kdhomes.nz`).
2. Add DNS at your registrar:
   - CNAME `www` → `dima-nz.github.io`
3. Wait for DNS to propagate (usually fast). GitHub will auto-issue HTTPS.

## 🛠️ Local dev (optional)
Just open `index.html` in your browser. No build tools required.

---

**Support**: Ping ChatGPT for edits any time. 👍
