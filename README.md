# Pōneke Building Services

A basic static html website 

[Go to the website](https://PonekeBuildingServices.github.io)


# Image Sizes
https://imageresizer.com/

Gallery thumbnails 360 x 250     
Gallery Full - 720 x 500    

pic01.jpg 434x434    
spotlight01.jpg 1440 x 900

Banner Image 1440 x 900

# SEO tips for a static html site
Static HTML sites have a massive natural advantage in speed and security, but because you don't have a CMS or plugins automating things in the background, consistency and manual configuration are your top priorities.

1. Essential On-Page HTML Tags

• Unique Title Tags. Give every .html file a distinct <title> under 60 characters, placing your primary keyword near the front.  
• Compelling Meta Descriptions. Add a unique <meta name="description"> (150–160 characters) to each page to improve click-through rates from search results.  
• Semantic Heading Structure. Use one <h1> per page for the main title, and structure subtopics logically with <h2> and <h3> tags without skipping levels.  
• Mobile Viewport Tag. Include <meta name="viewport" content="width=device-width, initial-scale=1.0"> in the <head> of every page so mobile devices scale your layout properly.  

2. URLs, Canonicals, and Indexing

• Clean URLs. Configure your host to serve clean paths (e.g., /about/ instead of /about.html) and enforce a single standard for trailing slashes.  
• Canonical Tags. Add <link rel="canonical" href="https://yourdomain.com"> to every page so search engines don't treat index.html, trailing slashes, or HTTP/HTTPS variations as duplicate content.  
• XML Sitemap & Robots.txt. Place a robots.txt file and an up-to-date sitemap.xml in your root directory so crawlers can easily find all your pages.  
• Proper 404 Handling. Configure a custom 404.html page that returns an actual 404 HTTP status code rather than redirecting broken links to your homepage.  

3. Media & Performance

• Modern Image Formats. Convert heavy PNGs and JPEGs to WebP or AVIF, and compress them before uploading.  
• Image Attributes. Always include descriptive alt text for accessibility and image search, plus explicit width and height attributes to prevent layout shifts.  
• Lazy Loading & Async Scripts. Add loading="lazy" to below-the-fold images and use defer or async on non-critical <script> tags to keep initial page loads instant.  

4. Architecture & Rich Results

• Deliberate Internal Linking. Without a CMS generating category archives or related-post widgets, manually link your pages together so you have zero "orphan" pages.  
• JSON-LD Structured Data. Embed Schema.org markup (like Article, LocalBusiness, or FAQPage) directly into your <head> to help your pages qualify for rich search snippets. You can review setup examples in Google Search Central's structured data guide.  
• Manual Indexing Pings. Static sites don't automatically notify search engines when updated, so submit new or heavily edited URLs directly through Google Search Console.  
If you share a bit more about your setup, I can tailor this with exact code snippets or config files:  
• Build method (hand-coded HTML vs. a generator like Astro, Hugo, or Jekyll)  
• Hosting provider (e.g., Netlify, Vercel, GitHub Pages, Cloudflare Pages)  
• Site type (portfolio, blog, local business, etc.)  
