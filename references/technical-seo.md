# Technical SEO Reference

## Domain & Hosting
- Domain is short, brandable, easy to spell (or direct-match for main target keyword)
- SSL certificate installed (HTTPS)
- Solid hosting uptime (99%+)
- CDN configured for speed (Cloudflare recommended)

## URL Architecture
Plan this BEFORE you build. Changing URLs later = pain.
- Flat structure (most pages 2-3 clicks from homepage)
- Logical hierarchy that scales
- URLs are short and descriptive
- Hyphens between words (not underscores)
- No dates, parameters, or IDs in URLs
- Lowercase only

Good: `/services/seo-audit/`
Bad: `/services/index.php?id=4&ref=main`

## Google Search Console (Day One)
- Property created and verified
- XML sitemap submitted
- Check for crawl errors
- Set up email notifications

## Google Analytics 4
- GA4 property created
- Tracking code on all pages
- Goals/conversions configured

## robots.txt
- Configured correctly
- Not blocking important pages
- Allows crawling of CSS/JS
- Use AI prompt: "Generate robots.txt rules to [description]"

## XML Sitemap
- Auto-generated and auto-updating
- Submitted to Search Console
- Includes all indexable pages
- No noindexed pages in sitemap

## Site Speed
- Images compressed + WebP format
- Lazy loading enabled for below-fold content
- CSS/JS minified
- Page loads under 3 seconds
- Use Compressor.io for lossless image compression
- Enable caching with Cloudflare
- WordPress: Use WP Rocket

## Core Web Vitals
- LCP (Largest Contentful Paint): < 2.5s
- FID/INP (Interaction to Next Paint): < 200ms
- CLS (Cumulative Layout Shift): < 0.1

## Mobile Optimization
- Responsive design
- Touch targets 48px minimum
- No horizontal scrolling
- Test on actual devices (not just emulators)

## Technical Foundation Checklist
- [ ] robots.txt configured
- [ ] XML sitemap generated (auto-updates)
- [ ] 404 page customized
- [ ] Canonical tags set up
- [ ] No accidental noindex tags
- [ ] Schema markup on key pages
- [ ] SSL certificate active
- [ ] No duplicate content

## Schema Markup
Add structured data to key pages. Use AI prompt:
- FAQ Schema: "Make FAQ Schema markup code for the following set of Questions and Answers: [list]"
- Hreflang tags: "Generate the hreflang tags for a page targeted to [country] in [language]"

## Common Technical Mistakes
- Dev noindex still on after launch (kills you)
- No SSL certificate
- No analytics installed
- Thin service pages with 100 words
- robots.txt blocking important content
- Missing canonical tags causing duplicate content
