# GEO Audit Report: IzyLaw

**Audit Date:** 2026-07-02
**URL:** https://izylaw.com
**Business Type:** SaaS — Legal practice-management / AI matter-analysis (pre-launch, waitlist landing page)
**Pages Analyzed:** 1 (single-page landing site; `/partner` referenced but out of scope)
**Stack Detected:** Next.js (prerendered/SSG) served via AWS CloudFront

---

## Executive Summary

**Overall GEO Score: 23/100 (Critical)**

IzyLaw's landing page is fast, server-rendered, and clearly written — a strong technical foundation — but it is **effectively invisible to AI search engines and generative answer engines**. There is **zero structured data**, **no robots.txt**, **no sitemap**, **no llms.txt**, **no canonical tag**, and **no Open Graph / Twitter metadata**. AI systems (ChatGPT, Claude, Perplexity, Google AI Overviews) have almost nothing machine-readable to latch onto, and the marketing copy scores poorly for citation-readiness (avg 28.8/100).

The good news: this is a pre-launch site, and **nearly every gap is a same-day fix**. Shipping the quick wins in this report would realistically move the score from *Critical* into the *Fair* range (60+) within a week, positioning IzyLaw to be discoverable the moment it launches.

### Score Breakdown

| Category | Score | Weight | Weighted Score |
|---|---|---|---|
| AI Citability | 30/100 | 25% | 7.5 |
| Brand Authority | 15/100 | 20% | 3.0 |
| Content E-E-A-T | 25/100 | 20% | 5.0 |
| Technical GEO | 40/100 | 15% | 6.0 |
| Schema & Structured Data | 0/100 | 10% | 0.0 |
| Platform Optimization | 10/100 | 10% | 1.0 |
| **Overall GEO Score** | | | **22.5 ≈ 23/100** |

---

## Critical Issues (Fix Immediately)

1. **Zero structured data (schema.org).** The page contains no JSON-LD. AI engines and Google rely on `Organization` and `SoftwareApplication` schema to recognize IzyLaw as an entity. Without it, IzyLaw is not a "known thing" to any AI model.
   *Fix:* Deploy the four JSON-LD blocks provided in `schema/` (Organization, SoftwareApplication, WebSite, FAQPage).

2. **No `robots.txt` (returns 404).** AI crawlers get no guidance and no sitemap pointer. A 404 is not a blocker by itself, but it signals an unconfigured site and leaves crawler policy undefined.
   *Fix:* Deploy the provided `robots.txt` (explicitly allows GPTBot, ClaudeBot, PerplexityBot, etc., and references the sitemap).

3. **No sitemap.xml.** Nothing tells crawlers which URLs exist. Next.js can generate this automatically.
   *Fix:* Add `app/sitemap.ts` (Next.js App Router) to emit `/` and `/partner`.

## High Priority Issues (Fix Within 1 Week)

4. **No `llms.txt` file.** The emerging standard that lets AI crawlers understand site purpose and structure is absent.
   *Fix:* Deploy the provided `llms.txt` at the site root.

5. **No Open Graph or Twitter Card metadata.** Only `viewport` and `description` meta tags exist. Shares to social/AI-cited platforms (LinkedIn, X, Slack, Discord) will render as bare links with no title/image — killing click-through and social citation signals.
   *Fix:* Add OG + Twitter tags via Next.js `metadata` export (see Technical section).

6. **No canonical URL.** `<link rel="canonical">` is missing, risking duplicate-content ambiguity (e.g. `www` vs apex, query-string variants).
   *Fix:* Add `alternates.canonical` to Next.js metadata.

7. **Low content citability (avg 28.8/100).** Of 8 content blocks, 0 are optimal length (134–167 words), 6 grade "F". Copy is punchy marketing prose, not the self-contained, fact-rich, question-answering passages AI engines quote.
   *Fix:* Add a FAQ section and 2–3 self-contained explainer passages (see Citability section).

## Medium Priority Issues (Fix Within 1 Month)

8. **Malformed H1.** The H1 renders as `Your Legal Team's AI Co-Pilot|` — a stray trailing pipe (`|`) leaks into the heading text. Clean, semantic headings matter for AI extraction.

9. **No E-E-A-T signals.** No About page, no founder/team bios, no company背景, no trust/security page despite the product's core pitch being "defensible work" and "7-year audit trail." AI models weight expertise and trust signals heavily for legal-adjacent products.

10. **Image missing alt text.** 1 of 2 images (`paper-cluster.png`) has an empty `alt` attribute.

11. **No brand entity presence.** No detectable LinkedIn company page, Crunchbase, G2/Capterra, or Wikipedia/Wikidata entry. Brand mentions correlate ~3× more strongly with AI visibility than backlinks.

## Low Priority Issues (Optimize When Possible)

12. **Missing security headers.** `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, and `Permissions-Policy` are all absent. Not a direct GEO factor, but a trust/quality signal — and important for a legal product.

13. **Thin internal linking.** Only 4 internal links (all to `/` and `/partner`). As content grows, add resource/blog pages to build topical depth.

---

## Category Deep Dives

### AI Citability (30/100)

| Metric | Value |
|---|---|
| Blocks analyzed | 8 |
| Average citability | 28.8/100 |
| Optimal-length passages (134–167 words) | 0 |
| Grade distribution | A:0  B:0  C:1  D:1  F:6 |

The single best-scoring block ("Be First. Shape What Comes Next." — 62/100, grade C) is the only one approaching citation-readiness. Everything else is short marketing fragments (21–32 words) that AI engines cannot lift as a standalone answer.

**What AI engines want:** self-contained passages of ~130–170 words that answer a specific question, lead with the answer, and include concrete facts/numbers.

**Recommended additions (highest leverage):**
- A **FAQ section** answering: *"What is IzyLaw?"*, *"How does IzyLaw's AI matter analysis work?"*, *"Does IzyLaw require data migration?"*, *"Is my firm's data secure with IzyLaw?"*, *"What practice areas does IzyLaw support?"* — each answered in 40–80 self-contained words. (Ships with the provided `FAQPage` schema.)
- A **"What is IzyLaw"** explainer paragraph (~150 words) that a model can quote verbatim: lead with a one-sentence definition, then capabilities, then differentiator (documents stay in Google Drive/OneDrive, no migration, 7-year audit trail).

### Brand Authority (15/100)

Pre-launch, so limited third-party footprint is expected — but there is currently **nothing** for AI models to corroborate the entity against. No external links from the page, no `sameAs` references.

**Actions:**
- Claim and populate: LinkedIn company page, Crunchbase, X/Twitter. Add them to the `sameAs` array in the Organization schema.
- Once live: pursue Product Hunt launch, G2/Capterra listings (legal-tech category), and founder posting on LinkedIn / relevant legal subreddits (r/Lawyertalk, r/LawFirm).
- Seed a Wikidata entry once notability criteria are met.

### Content E-E-A-T (25/100)

The product narrative is strong (defensibility, audit trail, guardrails) but there are **no signals proving who is behind it**. For a legal-adjacent AI tool, Trust and Expertise are decisive.

**Actions:**
- Add an **About / Team** page with founder names, backgrounds (legal + engineering), and LinkedIn links (feeds `founder`/`sameAs` in schema).
- Add a **Security & Trust** page (data handling, encryption, access controls, retention) — directly reinforces the "built to prove your work" pitch.
- State jurisdiction/company entity in the footer.

### Technical GEO (40/100)

**Strengths:** ✅ Server-rendered / prerendered (Next.js SSG) — AI crawlers see full HTML content (946 words) without executing JS. ✅ HTTPS + HTTP/2. ✅ CDN (CloudFront). ✅ Fast, cacheable (`x-nextjs-cache: HIT`).

**Gaps:**
| Item | Status |
|---|---|
| robots.txt | ❌ 404 |
| sitemap.xml | ❌ Missing |
| llms.txt | ❌ Missing |
| Canonical tag | ❌ Missing |
| Open Graph tags | ❌ Missing |
| Twitter Card tags | ❌ Missing |
| Security headers | ❌ All 6 missing |

**Next.js metadata fix** (in `app/layout.tsx` or `app/page.tsx`):
```ts
export const metadata = {
  metadataBase: new URL("https://izylaw.com"),
  title: "IzyLaw — Your Legal Team's AI Co-Pilot",
  description: "AI-powered matter analysis in one workspace. Documents stay in Google Drive or OneDrive — no migration. Join the waitlist for early access.",
  alternates: { canonical: "https://izylaw.com" },
  openGraph: {
    type: "website",
    url: "https://izylaw.com",
    title: "IzyLaw — Your Legal Team's AI Co-Pilot",
    description: "AI-powered matter analysis in one workspace. No data migration.",
    siteName: "IzyLaw",
    images: [{ url: "/images/og-image.png", width: 1200, height: 630, alt: "IzyLaw" }],
  },
  twitter: {
    card: "summary_large_image",
    title: "IzyLaw — Your Legal Team's AI Co-Pilot",
    description: "AI-powered matter analysis in one workspace. No data migration.",
    images: ["/images/og-image.png"],
  },
};
```

### Schema & Structured Data (0/100)

Zero JSON-LD present. This is the single highest-ROI fix. Deploy the four blocks in `schema/`:

| File | Type | Purpose |
|---|---|---|
| `schema/organization.jsonld` | Organization | Establishes IzyLaw as an entity; `sameAs` links social profiles |
| `schema/software-application.jsonld` | SoftwareApplication | Declares the product, category (legal/business), feature list |
| `schema/website.jsonld` | WebSite | Site-level identity |
| `schema/faqpage.jsonld` | FAQPage | Wins AI Overview / answer-engine citations (pair with an on-page FAQ) |

> **Note:** No fake `aggregateRating` or `offers` were included — the product is pre-launch with no public pricing or reviews. Fabricating them violates schema.org/Google guidelines and risks manual penalties. Add them once real pricing and reviews exist. Placeholders (founder name, social URLs, address) are marked `FILL_IN` and must be completed before deploying.

### Platform Optimization (10/100)

With no schema, no OG tags, and no brand footprint, IzyLaw is not positioned to appear in any AI answer surface. The schema + FAQ + llms.txt quick wins are the prerequisite; platform-specific distribution (Product Hunt, G2, LinkedIn thought leadership) follows post-launch.

---

## Quick Wins (Implement This Week)

1. **Deploy `robots.txt`** (provided) — explicitly welcomes AI crawlers + points to sitemap. *(5 min)*
2. **Deploy the 4 JSON-LD schema blocks** (provided) — biggest single GEO lift. *(30 min once placeholders filled)*
3. **Add `app/sitemap.ts`** to Next.js — auto-generates sitemap.xml. *(15 min)*
4. **Deploy `llms.txt`** (provided) at site root. *(5 min)*
5. **Add Open Graph + Twitter + canonical** via Next.js `metadata` (snippet above). *(20 min)*
6. **Fix the H1** — remove the stray trailing `|`. *(2 min)*
7. **Add `alt` text** to `paper-cluster.png`. *(2 min)*

## 30-Day Action Plan

### Week 1: Machine-Readability Foundation
- [ ] Deploy robots.txt, sitemap.xml, llms.txt
- [ ] Deploy Organization + SoftwareApplication + WebSite JSON-LD
- [ ] Add OG/Twitter/canonical metadata
- [ ] Fix H1 and image alt text

### Week 2: Citability & Content
- [ ] Add an on-page FAQ section (5+ Q&As, 40–80 words each) + deploy FAQPage schema
- [ ] Add a ~150-word "What is IzyLaw" self-contained explainer block
- [ ] Rewrite 2–3 feature blocks to be self-contained and fact-rich

### Week 3: E-E-A-T & Trust
- [ ] Publish About/Team page with founder bios + LinkedIn links
- [ ] Publish Security & Trust page
- [ ] Populate Organization `founder` and `sameAs` from real profiles

### Week 4: Brand Entity Building
- [ ] Claim LinkedIn company page, Crunchbase, X/Twitter
- [ ] Add security headers (HSTS, CSP, X-Content-Type-Options, etc.)
- [ ] Plan launch-day distribution (Product Hunt, legal-tech directories)

---

## Appendix: Pages Analyzed

| URL | Title | GEO Issues |
|---|---|---|
| https://izylaw.com | IzyLaw - Your Legal Team's AI Co-Pilot | 13 (3 critical, 4 high, 4 medium, 2 low) |

**Discovery data:** HTTP 200 · 946 words rendered server-side · 2 images (1 missing alt) · 4 internal links · 0 external links · 0 structured-data blocks · robots.txt 404 · no sitemap · no llms.txt · no canonical · no OG/Twitter tags.
