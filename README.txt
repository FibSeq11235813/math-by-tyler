Math by Tyler — Google Search branding update

If you have made edits since the last supplied website ZIP, use the patch rather than replacing your live site.
1. In your current index.html, remove existing rel="icon" links (and any old apple-touch-icon links). Paste the contents of head-snippet.html inside <head>, before </head>. If you already have og:site_name or WebSite JSON-LD, update those instead of duplicating them.
2. Add favicon.png and favicon.ico to the published site root, alongside index.html. Replace robots.txt with the supplied file, unless you have customized crawl rules; in that case merge the changes.
3. Commit and deploy on Render. Verify https://mathbytyler.com/favicon.png and https://mathbytyler.com/favicon.ico return images, and /robots.txt shows separate lines.
4. In Google Search Console, inspect https://mathbytyler.com/, test live URL and request indexing. Submit sitemap.xml if not already submitted.
Google chooses the final site name and icon; recrawling and processing may take days to weeks.
