# Nepal Tech Blog: SEO & Web Analytics Test Site

A simple, fast-loading blog built to practice and demonstrate **On-Page SEO**, **Google Search Console (GSC)**, and **Google Analytics 4 (GA4)** using real traffic and search data.

---

## What Is This Project?

This project is a lightweight, mobile-friendly blog focused on **tech careers and student life in Nepal** (e.g., landing tech internships in Kathmandu, student developer communities). 

Instead of just learning SEO theory, this project provides a live working website to:
1. Practice real **On-Page SEO** (meta tags, Schema structured data, sitemaps).
2. Connect and verify **Google Search Console** and submit sitemaps.
3. Install **Google Analytics 4 (GA4)** to track user visits and reading time.
4. Collect real data over 2–4 weeks to discuss confidently in job interviews.

---

## Project Structure

```text
d:\s\
├── index.html                           # Homepage (hub for all articles)
├── blog/
│   ├── tech-internships-nepal-guide.html     # Pillar article: Tech Internships in Nepal
│   └── cs-student-tech-meetups-kathmandu.html # Community article: Tech Meetups in Kathmandu
├── css/
│   └── style.css                        # Clean, responsive styles (fast loading, no bloat)
├── sitemap.xml                          # Sitemap listing all pages for Google
├── robots.txt                           # Instructions telling search bots to index the site
└── README.md                            # This guide
```

---

## Quick Setup Guide (4 Simple Steps)

### Step 1: Put the Site Online (Free via GitHub Pages)

Search engines need a public link to visit your site.

1. Create a new public repository on [GitHub](https://github.com/new) named `nepal-tech-blog`.
2. Open PowerShell in this folder and run:
   ```powershell
   cd d:\s
   git init
   git add .
   git commit -m "Initial commit: SEO blog site"
   git branch -M main
   git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/nepal-tech-blog.git
   git push -u origin main
   ```
3. In your GitHub repository:
   - Go to **Settings** > **Pages**.
   - Under **Branch**, select `main` and click **Save**.
   - Your site will be live at: `https://<YOUR-GITHUB-USERNAME>.github.io/nepal-tech-blog/`

---

### Step 2: Connect Google Analytics 4 (GA4)

1. Go to [analytics.google.com](https://analytics.google.com) and sign in.
2. Click **Admin (gear icon)** > **Create Property** (name it `Nepal Tech Blog`).
3. Select **Web** under data stream and enter your live website URL.
4. Copy your **Measurement ID** (it looks like `G-XXXXXXXXXX`).
5. In your code, replace `G-MEASUREMENT_ID` with your real ID in:
   - `index.html`
   - `blog/tech-internships-nepal-guide.html`
   - `blog/cs-student-tech-meetups-kathmandu.html`
6. Push the update to GitHub:
   ```powershell
   git add .
   git commit -m "Add GA4 measurement ID"
   git push
   ```
7. Visit your live site in an incognito tab and check GA4's **Realtime** report to confirm you see 1 active user.

---

### Step 3: Connect Google Search Console (GSC)

1. Go to [search.google.com/search-console](https://search.google.com/search-console).
2. Choose **URL prefix** and enter your live site address.
3. Choose the **HTML Tag** verification option:
   - Copy the verification code from the tag.
   - Paste it into `index.html` where it says `REPLACE_WITH_YOUR_GSC_VERIFICATION_TOKEN`.
   - Push to GitHub (`git add .`, `git commit -m "Add GSC verification"`, `git push`).
   - Click **Verify** in Search Console.
4. Go to **Sitemaps** in the Search Console sidebar:
   - Enter `sitemap.xml` and click **Submit**.
5. Use the **URL Inspection** search bar at the top, paste your homepage and blog URLs, and click **Request Indexing**.

---

### Step 4: What to Track for 2–4 Weeks

Check your dashboards once a week:
- **Google Search Console:**
  - **Impressions:** How many times your pages appeared in Google search results.
  - **Queries:** The exact search terms people typed when your site showed up.
  - **Clicks & Average Position:** Which topics are climbing toward page 1.
- **Google Analytics 4:**
  - **Engagement Time:** How long people spent reading your internship guide.
  - **Traffic Sources:** Direct, Organic Search, or Social.

---

## Talking Points

When someone asks about your SEO and Analytics experience:

> *"To understand SEO beyond theory, I created and launched an SEO test site tailored for tech students in Nepal. I handled the entire process:*
> - *Implemented on-page optimization, including Schema.org structured data (`BlogPosting` and `FAQPage`) and responsive, fast-loading HTML.*
> - *Configured XML sitemaps, robots.txt, and verified the property in Google Search Console.*
> - *Integrated Google Analytics 4 to track user engagement and reading time.*
> - *Monitored Search Console performance reports over several weeks to analyze impressions, queries, and CTR, using real search intent data to refine content and rankings."*
