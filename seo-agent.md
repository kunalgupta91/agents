# SEO Agent — Complete Build Guide

> This document is a self-contained blueprint for building a weekly AI-powered SEO agent for any Next.js website. Follow it end-to-end to go from zero SEO to a fully automated weekly ranking report committed to GitHub.

---

## What This Agent Does

1. **Pulls data** from Google Search Console every Monday
2. **Analyzes** keyword rankings, page performance, and content gaps using Claude AI
3. **Commits a markdown report** to `seo-reports/YYYY-MM-DD.md` in the GitHub repo
4. **You review** the report and tell Claude which suggestions to implement

Architecture: **GitHub Actions** (scheduler) + **Node.js script** (data + AI) + **Google Search Console API** (ranking data) + **Anthropic Claude API** (analysis)

---

## Part 1 — One-Time SEO Foundation Fixes

Before the agent can be useful, the website needs a proper SEO foundation. These are one-time changes.

### 1.1 The Client Component Problem (Next.js 14 App Router)

Next.js 14 does **not** allow `export const metadata` inside `'use client'` components. If all your pages use hooks (like `useLanguage()`), they are client components and cannot export metadata.

**Fix — Two-file split pattern:**

For every page, rename the existing file to `XxxClient.tsx` and create a new thin server wrapper `page.tsx`:

```
src/app/about/
  ├── AboutClient.tsx   ← existing page.tsx content, unchanged
  └── page.tsx          ← NEW: server component, exports metadata + renders <AboutClient />
```

**New `page.tsx` pattern (same for every page):**
```tsx
import type { Metadata } from 'next';
import AboutClient from './AboutClient';

export const metadata: Metadata = {
  title: 'About [Site] — [Tagline] | [Brand]',
  description: '...',
  keywords: '...',
  alternates: { canonical: 'https://yoursite.com/about' },
  openGraph: {
    title: '...',
    description: '...',
    url: 'https://yoursite.com/about',
    type: 'website',
    images: [{ url: 'https://yoursite.com/og-image.jpg', width: 1200, height: 630 }],
  },
  twitter: { card: 'summary_large_image', title: '...', images: ['https://yoursite.com/og-image.jpg'] },
};

export default function AboutPage() {
  return <AboutClient />;
}
```

### 1.2 Root Layout (`src/app/layout.tsx`) — Required Changes

Add these to the existing metadata export:

```tsx
import Script from 'next/script';

const BASE_URL = 'https://yoursite.com';

export const metadata: Metadata = {
  metadataBase: new URL(BASE_URL),   // CRITICAL — all relative og:image paths depend on this
  title: {
    default: "Site Name — Tagline",
    template: '%s | Site Name',      // per-page titles become "Page Title | Site Name"
  },
  description: '...',
  keywords: '...',
  alternates: { canonical: BASE_URL },
  openGraph: {
    siteName: 'Site Name',
    locale: 'en_IN',                 // change to your locale
    type: 'website',
    images: [{ url: `${BASE_URL}/og-image.jpg`, width: 1200, height: 630 }],
  },
  twitter: { card: 'summary_large_image' },
  verification: { google: 'REPLACE_WITH_GSC_VERIFICATION_CODE' },
  robots: { index: true, follow: true, googleBot: { index: true, follow: true } },
};
```

Add JSON-LD structured data inside `<body>` using `next/script`:

```tsx
export default function RootLayout({ children }) {
  const orgSchema = {
    '@context': 'https://schema.org',
    '@type': 'Organization',
    name: 'Your Site Name',
    url: BASE_URL,
    logo: `${BASE_URL}/og-image.jpg`,
    description: '...',
    address: {
      '@type': 'PostalAddress',
      streetAddress: '...',
      addressLocality: '...',
      addressRegion: '...',
      addressCountry: 'IN',
    },
  };

  return (
    <html lang="en">
      <body>
        <Script id="schema-org" type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(orgSchema) }} />
        {children}
      </body>
    </html>
  );
}
```

### 1.3 Sitemap (`src/app/sitemap.ts`)

```ts
import { MetadataRoute } from 'next';

const BASE_URL = 'https://yoursite.com';

export default function sitemap(): MetadataRoute.Sitemap {
  const pages = [
    { path: '',           priority: 1.0, changeFrequency: 'weekly'  as const },
    { path: '/about',     priority: 0.8, changeFrequency: 'monthly' as const },
    { path: '/contact',   priority: 0.9, changeFrequency: 'monthly' as const },
    // add all your pages here
  ];

  return pages.map(({ path, priority, changeFrequency }) => ({
    url: `${BASE_URL}${path}`,
    lastModified: new Date(),
    changeFrequency,
    priority,
  }));
}
```

Served automatically at `/sitemap.xml` — no config needed.

### 1.4 Robots (`src/app/robots.ts`)

```ts
import { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: '*', allow: '/', disallow: ['/api/'] }],
    sitemap: 'https://yoursite.com/sitemap.xml',
    host: 'https://yoursite.com',
  };
}
```

Served automatically at `/robots.txt`.

### 1.5 OG Image

Create `public/og-image.jpg` — 1200×630 pixels. This is the image shown when your link is shared on WhatsApp, Twitter, LinkedIn etc. Design it with your brand name, logo, and tagline. Use an existing brand image as placeholder until a designed version is ready.

---

## Part 2 — Google Search Console Setup (Manual)

Do these steps once before the agent can run.

### Step 1 — Add Property
Go to `search.google.com/search-console` → Add Property → **Domain** type → enter your domain (e.g. `aeroland.co.in`).

### Step 2 — Verify via DNS (Hostinger)
GSC gives you a TXT record like `google-site-verification=XXXX`.
- Hostinger: hPanel → Domains → Manage → DNS Zone Editor
- Add TXT record at `@` with the value GSC gave you
- Click Verify in GSC (takes 1–24 hours to propagate)

### Step 3 — Google Cloud Project
1. Go to `console.cloud.google.com` → Create new project → name it e.g. "MySite SEO"
2. Enable APIs: search for "Google Search Console API" → Enable
3. Go to IAM → Service Accounts → Create service account
   - Name: `mysite-seo-agent`
   - Role: none needed at project level
4. Open the service account → Keys → Add Key → JSON → Download
5. The file looks like: `{ "type": "service_account", "project_id": "...", "private_key": "...", ... }`

### Step 4 — Connect Service Account to GSC
In GSC → Settings → Users and Permissions → Add User → paste the service account email (looks like `mysite-seo-agent@your-project.iam.gserviceaccount.com`) → Permission: **Full**

### Step 5 — Add Secrets to GitHub
Go to GitHub repo → Settings → Secrets and Variables → Actions → New repository secret:

| Secret Name | Value |
|-------------|-------|
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Full JSON key content, minified: `cat key.json \| jq -c .` |
| `ANTHROPIC_API_KEY` | Your Claude API key from `console.anthropic.com` |
| `GH_PAT` | GitHub Personal Access Token with `repo` + `workflow` scopes |

### Step 6 — Add GSC Verification to Layout
After GSC is verified, go to GSC → Settings → Ownership Verification → HTML tag method → copy the `content` value (e.g. `abc123xyz`).
Put it in `layout.tsx`:
```tsx
verification: { google: 'abc123xyz' }
```

### Step 7 — Submit Sitemap
GSC → Sitemaps → Add `https://yoursite.com/sitemap.xml` → Submit

---

## Part 3 — Weekly SEO Agent Code

### Directory Structure

```
project-root/
├── scripts/
│   ├── seo-agent.js      ← main script
│   ├── package.json      ← script-only dependencies
│   └── .gitignore        ← ignores node_modules
├── seo-reports/
│   └── .gitkeep          ← keeps folder tracked by git
└── .github/
    └── workflows/
        └── seo-agent.yml ← GitHub Actions cron
```

### `scripts/package.json`

```json
{
  "name": "seo-scripts",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "googleapis": "^144.0.0",
    "@anthropic-ai/sdk": "^0.39.0"
  }
}
```

### `scripts/.gitignore`

```
node_modules/
package-lock.json
```

### `scripts/seo-agent.js` — Full Script

```js
'use strict';

const { google } = require('googleapis');
const Anthropic = require('@anthropic-ai/sdk');
const fs = require('fs');
const path = require('path');

// ── Config ────────────────────────────────────────────────────────────────────
const SITE_URL = 'sc-domain:yoursite.com';   // GSC "Domain" property format
const BASE_URL = 'https://yoursite.com';
const REPORT_DIR = path.join(__dirname, '..', 'seo-reports');

const TARGET_KEYWORDS = [
  // Add your target keywords here — these are tracked every week
  'keyword one',
  'keyword two',
  'keyword three',
];

const PAGES = [
  { path: '/',        title: 'Your Home Page Title' },
  { path: '/about',   title: 'Your About Page Title' },
  { path: '/contact', title: 'Your Contact Page Title' },
  // add all pages
];

// ── GSC Auth ──────────────────────────────────────────────────────────────────
async function getGSCClient() {
  const json = process.env.GOOGLE_SERVICE_ACCOUNT_JSON;
  if (!json) throw new Error('GOOGLE_SERVICE_ACCOUNT_JSON env var missing');
  const credentials = JSON.parse(json);
  const auth = new google.auth.GoogleAuth({
    credentials,
    scopes: ['https://www.googleapis.com/auth/webmasters.readonly'],
  });
  return google.searchconsole({ version: 'v1', auth });
}

// ── Fetch GSC Data ────────────────────────────────────────────────────────────
async function fetchGSCData(gsc) {
  const end = new Date();
  const start = new Date();
  start.setDate(start.getDate() - 7);
  const fmt = (d) => d.toISOString().split('T')[0];

  const [queriesRes, pagesRes] = await Promise.all([
    gsc.searchanalytics.query({
      siteUrl: SITE_URL,
      requestBody: { startDate: fmt(start), endDate: fmt(end), dimensions: ['query'], rowLimit: 25, dataState: 'all' },
    }),
    gsc.searchanalytics.query({
      siteUrl: SITE_URL,
      requestBody: { startDate: fmt(start), endDate: fmt(end), dimensions: ['page'], rowLimit: 20, dataState: 'all' },
    }),
  ]);

  // Track each target keyword individually
  const keywordTracking = await Promise.all(
    TARGET_KEYWORDS.map(async (kw) => {
      try {
        const res = await gsc.searchanalytics.query({
          siteUrl: SITE_URL,
          requestBody: {
            startDate: fmt(start), endDate: fmt(end),
            dimensions: ['query'], rowLimit: 5, dataState: 'all',
            dimensionFilterGroups: [{
              filters: [{ dimension: 'query', operator: 'contains', expression: kw.toLowerCase() }],
            }],
          },
        });
        return { keyword: kw, rows: res.data.rows || [] };
      } catch (e) {
        return { keyword: kw, rows: [], error: e.message };
      }
    })
  );

  return {
    period: { start: fmt(start), end: fmt(end) },
    topQueries: queriesRes.data.rows || [],
    pagePerformance: pagesRes.data.rows || [],
    keywordTracking,
  };
}

// ── Claude Analysis ───────────────────────────────────────────────────────────
async function analyzeWithClaude(gscData) {
  const client = new Anthropic();

  const topQueriesSummary = gscData.topQueries.slice(0, 15)
    .map(r => `  - "${r.keys[0]}": ${r.clicks} clicks, ${r.impressions} impressions, pos ${r.position?.toFixed(1)}`)
    .join('\n') || '  (No data yet — site may be new)';

  const keywordSummary = gscData.keywordTracking
    .map(({ keyword, rows }) =>
      rows.length
        ? `  - "${keyword}": pos ${rows[0].position?.toFixed(1)}, ${rows[0].impressions} impressions`
        : `  - "${keyword}": NOT RANKING`
    ).join('\n');

  const pagesSummary = gscData.pagePerformance
    .map(r => `  - ${r.keys[0].replace(BASE_URL, '') || '/'}: ${r.clicks} clicks, pos ${r.position?.toFixed(1)}`)
    .join('\n') || '  (No page data yet)';

  const pageMetadata = PAGES.map(p => `  - ${p.path}: "${p.title}"`).join('\n');

  const prompt = `You are an SEO specialist analyzing the website ${BASE_URL}.

## GSC Data — ${gscData.period.start} to ${gscData.period.end}

### Top Organic Queries:
${topQueriesSummary}

### Page Performance:
${pagesSummary}

### Target Keyword Rankings:
${keywordSummary}

### Current Page Titles:
${pageMetadata}

## Your Task

Provide the following in clean markdown:

1. **Executive Summary** (3–4 sentences): Overall SEO health this week.
2. **Top Keyword Opportunities** (5 bullets): Which target keywords to focus on and exactly how.
3. **Content Gaps** (3–5 bullets): Topics users search for that the site doesn't cover yet.
4. **Quick Wins** (3 bullets): Specific changes under 1 hour each (e.g. "Update /about H1 to include 'keyword'").
5. **Metadata Rewrites**: Exact new title/description for any underperforming pages.
6. **#1 Priority This Week**: One single highest-impact action.

Be specific and data-driven. Under 800 words total.`;

  const msg = await client.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 1500,
    messages: [{ role: 'user', content: prompt }],
  });

  return msg.content[0].type === 'text' ? msg.content[0].text : '';
}

// ── Report Generator ──────────────────────────────────────────────────────────
function generateReport(gscData, analysis) {
  const today = new Date().toISOString().split('T')[0];

  const topQueriesTable = [
    '| Query | Clicks | Impressions | Avg Position |',
    '|-------|--------|-------------|--------------|',
    ...gscData.topQueries.slice(0, 15).map(r =>
      `| ${r.keys[0]} | ${r.clicks} | ${r.impressions} | ${r.position?.toFixed(1) ?? '—'} |`
    ),
  ].join('\n');

  const keywordTable = [
    '| Target Keyword | Status | Avg Position | Impressions |',
    '|----------------|--------|--------------|-------------|',
    ...gscData.keywordTracking.map(({ keyword, rows }) =>
      rows.length
        ? `| ${keyword} | Ranking | ${rows[0].position?.toFixed(1)} | ${rows[0].impressions} |`
        : `| ${keyword} | Not Ranking | — | 0 |`
    ),
  ].join('\n');

  const pagesTable = [
    '| Page | Clicks | Impressions | Avg Position |',
    '|------|--------|-------------|--------------|',
    ...gscData.pagePerformance.map(r =>
      `| ${r.keys[0].replace(BASE_URL, '') || '/'} | ${r.clicks} | ${r.impressions} | ${r.position?.toFixed(1) ?? '—'} |`
    ),
  ].join('\n');

  return `# SEO Report — ${today}

> Weekly AI SEO Agent | Period: ${gscData.period.start} → ${gscData.period.end}

---

## AI Analysis

${analysis}

---

## Raw Data

### Top Organic Queries
${gscData.topQueries.length ? topQueriesTable : '_No query data yet._'}

### Page Performance
${gscData.pagePerformance.length ? pagesTable : '_No page data yet._'}

### Target Keyword Tracking
${keywordTable}

---
_Generated: ${new Date().toUTCString()} | Model: claude-sonnet-4-6 | Source: Google Search Console API_
`;
}

// ── Main ──────────────────────────────────────────────────────────────────────
async function main() {
  console.log('Starting SEO Agent...');
  if (!fs.existsSync(REPORT_DIR)) fs.mkdirSync(REPORT_DIR, { recursive: true });

  const today = new Date().toISOString().split('T')[0];
  const reportPath = path.join(REPORT_DIR, `${today}.md`);

  try {
    console.log('Fetching GSC data...');
    const gsc = await getGSCClient();
    const gscData = await fetchGSCData(gsc);
    console.log(`Got ${gscData.topQueries.length} queries, ${gscData.pagePerformance.length} pages`);

    console.log('Calling Claude for analysis...');
    const analysis = await analyzeWithClaude(gscData);

    const report = generateReport(gscData, analysis);
    fs.writeFileSync(reportPath, report, 'utf-8');
    console.log(`Report saved: ${reportPath}`);
  } catch (err) {
    console.error('Agent error:', err);
    fs.writeFileSync(reportPath, `# SEO Report — ${today}\n\n**Error:** ${err.message}\n\nCheck GitHub Actions logs.\n`);
    process.exit(1);
  }
}

main();
```

### `.github/workflows/seo-agent.yml`

```yaml
name: Weekly SEO Agent

on:
  schedule:
    - cron: '30 3 * * 1'   # Every Monday 09:00 IST (03:30 UTC)
  workflow_dispatch:         # Manual trigger for testing

permissions:
  contents: write

jobs:
  seo-report:
    name: Generate SEO Report
    runs-on: ubuntu-latest
    timeout-minutes: 15

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          token: ${{ secrets.GH_PAT }}

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install script dependencies
        run: npm install --prefix scripts

      - name: Run SEO agent
        env:
          GOOGLE_SERVICE_ACCOUNT_JSON: ${{ secrets.GOOGLE_SERVICE_ACCOUNT_JSON }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: node scripts/seo-agent.js

      - name: Commit report
        run: |
          git config user.name "SEO Bot"
          git config user.email "seo-bot@yoursite.com"
          git add seo-reports/
          git diff --staged --quiet || git commit -m "chore: weekly SEO report $(date +%Y-%m-%d)"
          git push
```

---

## Part 4 — Customising for Your Project

When reusing this for a new website, change these values:

| Placeholder | Replace with |
|-------------|-------------|
| `sc-domain:yoursite.com` | Your GSC domain property (keep `sc-domain:` prefix) |
| `https://yoursite.com` | Your actual domain |
| `TARGET_KEYWORDS` array | Your target search keywords |
| `PAGES` array | Your site's pages and their current titles |
| `seo-bot@yoursite.com` | Any email for the git commit author |
| Metadata titles/descriptions | Per-page SEO copy for your content |

---

## Part 5 — Verification Checklist

After setting everything up, verify in this order:

- [ ] `npm run build` — zero TypeScript errors
- [ ] `localhost:3000/sitemap.xml` — lists all pages
- [ ] `localhost:3000/robots.txt` — shows correct rules
- [ ] View page source on each page — unique `<title>` per page
- [ ] Deploy to Vercel — build passes
- [ ] GSC domain verified ✓
- [ ] Sitemap submitted to GSC ✓
- [ ] GitHub secrets added (`GOOGLE_SERVICE_ACCOUNT_JSON`, `ANTHROPIC_API_KEY`, `GH_PAT`)
- [ ] GitHub Actions → Run workflow manually → `seo-reports/YYYY-MM-DD.md` committed ✓
- [ ] `search.google.com/test/rich-results` → Organization schema detected ✓
- [ ] `opengraph.xyz` → OG image, title, description render correctly ✓

---

## Part 6 — Cost Estimate

| Service | Cost |
|---------|------|
| Google Search Console API | Free |
| GitHub Actions | Free (2000 min/month on free tier) |
| Claude API (claude-sonnet-4-6, ~1500 tokens/week) | ~$0.01/week (~₹1/week) |
| Vercel hosting | Free tier |
| **Total** | **~₹4/month** |

---

## Part 7 — What the Weekly Report Looks Like

```
seo-reports/
├── 2026-05-05.md
├── 2026-05-12.md
└── 2026-05-19.md
```

Each report contains:
1. **AI Analysis** — executive summary, keyword opportunities, content gaps, quick wins, metadata rewrites, #1 priority
2. **Top Organic Queries table** — what people searched to find your site
3. **Page Performance table** — clicks and ranking per page
4. **Target Keyword Tracking table** — position for each of your target keywords

After reading the report, tell Claude: "Implement the quick wins from this week's SEO report" and paste the relevant section.
