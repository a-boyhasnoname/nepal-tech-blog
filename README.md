# SEO Test Site & Analytics Project: Nepal Tech & Student Life

This repository contains a lightweight, responsive, and search-optimized blog tailored for Nepali IT/CS students and junior developers.

---

## 📁 Project Structure

```text
├── index.html                           # Homepage with structured hub architecture
├── blog/
│   ├── tech-internships-nepal-guide.html # Pillar article targeting high-intent career keywords
│   └── cs-student-tech-meetups-kathmandu.html # Cluster article on tech communities
├── css/
│   └── style.css                        # Lightweight semantic CSS (Zero layout shifts, sub-second LCP)
├── sitemap.xml                          # XML Sitemap submitted to search engines
└── robots.txt                           # Web crawler directive
```

---

## 🚀 Step 1: Deploy Live (Under 2 Minutes)

To connect Google Search Console and GA4, your site must be live with HTTPS.

### Option A: Free Vercel Deployment (Recommended)
1. Install or run Vercel CLI:
   ```powershell
   npx vercel
   ```
2. Follow prompts to deploy. You will get a live URL like `https://nepal-tech-hub.vercel.app`.

### Option B: Free GitHub Pages Deployment
1. Initialize git and push to GitHub:
   ```powershell
   git init
   git add .
   git commit -m "feat: complete SEO optimized test blog"
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```
2. In GitHub repository settings: **Settings > Pages > Branch: `main` > Save**.

---

## 📈 Step 2: Connect Google Analytics 4 (GA4)

1. Sign in to [Google Analytics](https://analytics.google.com).
2. Click **Admin** (gear icon) > **Create Property** (e.g., `Nepal Tech Blog`).
3. Create a **Web Data Stream**:
   - Website URL: `https://your-deployed-domain.vercel.app`
   - Stream Name: `Nepal Tech Web`
4. Copy your **Measurement ID** (`G-XXXXXXXXXX`).
5. Open your files and replace `G-MEASUREMENT_ID` in:
   - `index.html`
   - `blog/tech-internships-nepal-guide.html`
   - `blog/cs-student-tech-meetups-kathmandu.html`

---

## 🔍 Step 3: Connect Google Search Console (GSC)

1. Navigate to [Google Search Console](https://search.google.com/search-console).
2. Choose **URL prefix**: Enter your full URL (e.g., `https://your-deployed-domain.vercel.app`).
3. Verification:
   - Copy the meta tag verification token and replace `REPLACE_WITH_YOUR_GSC_VERIFICATION_TOKEN` in `index.html`.
   - Redeploy or push. Click **Verify**.
4. In GSC, click **Sitemaps** in the sidebar:
   - Submit `sitemap.xml`.
5. Go to **URL Inspection**, enter `https://your-deployed-domain.vercel.app/` and click **Request Indexing**. Repeat for your blog posts.

---

## 📊 Step 4: Tracking & Metrics for Your Interview

Track the site over 2 to 4 weeks and record:
- **Search Queries:** Which keywords triggered impressions (e.g., *tech internships nepal*, *csit internships*).
- **CTR (Click-Through Rate):** Which meta titles attracted the highest click percentage.
- **Average Position:** How rank changed from week 1 to week 4.
- **GA4 Engagement Time & Scroll Depth:** Average time spent reading the guide.

### Talking Points in an Interview:
- *"I tested structured data markup (`BlogPosting` and `FAQPage` Schema) and monitored SERP rich snippets."*
- *"I used Google Search Console performance reports to identify secondary queries that generated impressions and re-optimized heading tags to boost ranking positions."*
- *"I built the site with pure semantic HTML/CSS to guarantee a 100/100 Core Web Vitals score, eliminating performance as a ranking bottleneck."*
