# Technical SEO Guide

Technical SEO ensures that search engines can efficiently crawl, index, and render your website.

## Crawlability

### Robots.txt
- Place `robots.txt` at the root of your domain
- Use it to block access to non-public or duplicate content
- Never block CSS or JavaScript files needed for rendering
- Include a reference to your XML sitemap

```
User-agent: *
Disallow: /admin/
Disallow: /private/
Allow: /

Sitemap: https://example.com/sitemap.xml
```

### XML Sitemaps
- Include all important, indexable pages
- Keep sitemaps under 50,000 URLs or 50MB
- Use sitemap index files for large sites
- Update sitemaps when content changes
- Submit sitemaps via Google Search Console and Bing Webmaster Tools
- Include `<lastmod>` dates that reflect actual content changes

### Crawl Budget
- Fix or remove broken internal links (404 errors)
- Reduce redirect chains (no more than 1 redirect)
- Block unimportant pages from crawling
- Use pagination correctly (rel="next"/"prev" or load-more patterns)

## Indexing

### Canonical Tags
- Use `<link rel="canonical">` on every page
- Self-referencing canonicals are a best practice
- Point duplicate/similar pages to the preferred version
- Use absolute URLs in canonical tags

### Meta Robots
- Use `noindex` to prevent indexing of thin or duplicate pages
- Use `nofollow` sparingly and only when needed
- Common patterns: `noindex, follow` for filtered pages

### Indexing Controls
- Monitor index coverage in Google Search Console
- Use the URL Inspection tool for individual page checks
- Address "Discovered - currently not indexed" issues
- Request indexing for important new or updated pages

## Site Architecture

### URL Structure
- Flat architecture: important pages within 3 clicks of homepage
- Logical hierarchy reflecting content categories
- Consistent URL patterns across the site

### Navigation
- Clear primary navigation with descriptive labels
- Breadcrumb navigation for hierarchical sites
- HTML sitemap for users and search engines
- Footer links to important secondary pages

## Performance

### Core Web Vitals
- **LCP (Largest Contentful Paint)**: Target < 2.5 seconds
  - Optimize server response time
  - Preload critical resources
  - Optimize images and fonts
- **INP (Interaction to Next Paint)**: Target < 200ms
  - Minimize JavaScript execution time
  - Break up long tasks
  - Use web workers for heavy computation
- **CLS (Cumulative Layout Shift)**: Target < 0.1
  - Set dimensions on images and videos
  - Reserve space for dynamic content
  - Avoid inserting content above existing content

### Page Speed
- Enable compression (gzip/Brotli)
- Minify CSS, JavaScript, and HTML
- Leverage browser caching with appropriate headers
- Use a Content Delivery Network (CDN)
- Implement critical CSS inlining
- Defer non-critical JavaScript

## Security

- Use HTTPS across the entire site
- Implement HSTS headers
- Keep SSL/TLS certificates valid and up to date
- Set up proper security headers (CSP, X-Frame-Options, etc.)

## Structured Data

- Implement relevant Schema.org markup (JSON-LD preferred)
- Validate structured data using Google's Rich Results Test
- Common types: Organization, Article, Product, FAQ, HowTo, BreadcrumbList
- See the [schema-examples directory](../schema-examples/) for templates

## International SEO

- Use `hreflang` tags for multilingual/multi-regional sites
- Implement consistent URL structures for language variants
- Use the correct language and region codes
- Include a self-referencing hreflang on each page

## Mobile Optimization

- Google uses mobile-first indexing — the mobile version is primary
- Use responsive design (single URL, dynamic serving)
- Ensure content parity between mobile and desktop
- Test with Google's Mobile-Friendly Test
- Avoid intrusive interstitials on mobile
