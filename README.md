# Golden Illusions Photography — GitHub Pages Site

**goldenillusions.com** migrated from Wix to static HTML/CSS/JS for GitHub Pages hosting.

---

## 📁 File Structure

```
golden-illusions/
├── index.html               ← Home page
├── portfolio.html           ← Full portfolio gallery
├── wedding.html             ← Wedding gallery
├── family.html              ← Family gallery
├── baby.html                ← Baby/newborn gallery
├── graduation.html          ← Graduation gallery
├── nature.html              ← Nature gallery
├── pricing.html             ← Pricing overview
├── pricing-wedding.html     ← Wedding pricing detail
├── pricing-family.html      ← Family session pricing
├── pricing-baby.html        ← Baby session pricing
├── pricing-senior.html      ← Senior portrait pricing
├── pricing-other.html       ← Other services
├── contact.html             ← Contact form
├── about.html               ← About Jessica Golden
├── css/
│   └── style.css            ← All styles
├── js/
│   └── nav.js               ← Navigation + lightbox JS
└── README.md                ← This file
```

---

## 🚀 How to Deploy to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **"New repository"**
3. Name it: `goldenillusions` (or your custom name)
4. Set to **Public**
5. Click **"Create repository"**

### Step 2: Upload Your Files

**Option A — GitHub Web Interface (easiest):**
1. In your new repository, click **"uploading an existing file"**
2. Drag and drop ALL files and folders from this project
3. Click **"Commit changes"**

**Option B — GitHub Desktop App:**
1. Download [GitHub Desktop](https://desktop.github.com/)
2. Clone your repository to your computer
3. Copy all project files into the cloned folder
4. Commit and push

**Option C — Command Line (git):**
```bash
cd golden-illusions
git init
git add .
git commit -m "Initial site upload"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/goldenillusions.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. In your repository, go to **Settings** → **Pages**
2. Under **"Source"**, select **"Deploy from a branch"**
3. Select branch: **main** / folder: **/ (root)**
4. Click **Save**
5. Your site will be live at: `https://YOUR_USERNAME.github.io/goldenillusions/`

### Step 4 (Optional): Connect Your Custom Domain

To use **goldenillusions.com** instead of the github.io address:

1. In GitHub Pages settings, enter `www.goldenillusions.com` in the **Custom domain** field
2. Save — GitHub will create a `CNAME` file automatically
3. Log into your domain registrar (wherever you bought the domain)
4. Update your DNS settings:
   - Add a **CNAME record**: `www` → `YOUR_USERNAME.github.io`
   - Or add **A records** pointing to GitHub's IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
5. DNS changes can take up to 48 hours to propagate

---

## 📬 Setting Up the Contact Form

The contact form on `contact.html` uses [Formspree](https://formspree.io) — a free service that forwards form submissions to your email.

1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form — you'll get an endpoint URL like `https://formspree.io/f/xabcdefg`
3. In `contact.html`, find this line:
   ```html
   <form class="contact-form" action="https://formspree.io/f/goldenillusions" method="POST">
   ```
4. Replace `goldenillusions` with your actual Formspree form ID
5. Test by submitting the form — submissions go straight to your email

**Alternative:** Replace the form with a `mailto:` link, or use [Netlify Forms](https://www.netlify.com/products/forms/) if you switch to Netlify hosting.

---

## 🖼️ About the Photos

All photos currently link directly to your existing **Wix CDN** (static.wixstatic.com). This works immediately and requires no changes.

**Important:** If you ever close your Wix account or your plan changes, these photo URLs may stop working. To future-proof the site:
1. Download your photos from your Wix dashboard (Media Manager)
2. Create an `images/` folder in your GitHub repository
3. Upload photos there
4. Update the `src` URLs in each HTML file to point to `images/your-photo.jpg`

---

## ✏️ Updating Content

All content is plain HTML — no CMS or login required. To update:

- **Change pricing** → Edit the relevant `pricing-*.html` file
- **Add photos** → Add `<img>` tags inside the `.gallery-masonry` div in a gallery page
- **Update contact info** → Search for `(507) 398-3167` and `goldenillusions@gmail.com` across all files
- **Edit the About page** → Edit `about.html`

---

## 🎨 Design Notes

- **Colors:** Cream/parchment background (`#f5f0e1`), deep chocolate brown nav (`#3b1f0e`), gold accents
- **Fonts:** Playfair Display (headings/italic), Cormorant Garamond (body), Cinzel (nav/labels)
- **Features:** Animated hero, masonry photo galleries, click-to-zoom lightbox, dropdown navigation, mobile responsive

---

*Built for GitHub Pages — no server, no database, no monthly fees.*
