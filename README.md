# Pōneke Building Services

A basic static html website 

[Go to the website](https://PonekeBuildingServices.github.io)

https://search.google.com/test/rich-results

# Image Sizes
https://imageresizer.com/

Gallery thumbnails 360 x 250     
Gallery Full - 720 x 500    

pic01.jpg 434x434    
spotlight01.jpg 1440 x 900

Banner Image 1440 x 900

# SEO tips for a static html site

Static HTML sites have a massive natural advantage in speed and security, but because you don't have a CMS or plugins automating things in the background, **consistency and manual configuration are your top priorities**.

### 1. Essential On-Page HTML Tags
* **Unique Title Tags.** Give every `.html` file a distinct `<title>` under 60 characters, placing your primary keyword near the front.
* **Compelling Meta Descriptions.** Add a unique `<meta name="description">` (150–160 characters) to each page to improve click-through rates from search results.
* **Semantic Heading Structure.** Use one `<h1>` per page for the main title, and structure subtopics logically with `<h2>` and `<h3>` tags without skipping levels.
* **Mobile Viewport Tag.** Include `<meta name="viewport" content="width=device-width, initial-scale=1.0">` in the `<head>` of every page so mobile devices scale your layout properly.

### 2. URLs, Canonicals, and Indexing
* **Clean URLs.** Configure your host to serve clean paths (e.g., `/about/` instead of `/about.html`) and enforce a single standard for trailing slashes.
* **Canonical Tags.** Add `<link rel="canonical" href="https://yourdomain.com">` to every page so search engines don't treat `index.html`, trailing slashes, or HTTP/HTTPS variations as duplicate content.
* **XML Sitemap & Robots.txt.** Place a `robots.txt` file and an up-to-date `sitemap.xml` in your root directory so crawlers can easily find all your pages.
* **Proper 404 Handling.** Configure a custom `404.html` page that returns an actual `404` HTTP status code rather than redirecting broken links to your homepage.

### 3. Media & Performance
* **Modern Image Formats.** Convert heavy PNGs and JPEGs to WebP or AVIF, and compress them before uploading.
* **Image Attributes.** Always include descriptive `alt` text for accessibility and image search, plus explicit `width` and `height` attributes to prevent layout shifts.
* **Lazy Loading & Async Scripts.** Add `loading="lazy"` to below-the-fold images and use `defer` or `async` on non-critical `<script>` tags to keep initial page loads instant.

### 4. Architecture & Rich Results
* **Deliberate Internal Linking.** Without a CMS generating category archives or related-post widgets, manually link your pages together so you have zero "orphan" pages.
* **JSON-LD Structured Data.** Embed Schema.org markup (like `Article`, `LocalBusiness`, or `FAQPage`) directly into your `<head>` to help your pages qualify for rich search snippets. You can review setup examples in [Google Search Central's structured data guide](https://google.com).
* **Manual Indexing Pings.** Static sites don't automatically notify search engines when updated, so submit new or heavily edited URLs directly through [Google Search Console](https://google.com).

# Website Improvement Checklist: Pōneke Building Services

The biggest priority for **Pōneke Building Services** is replacing the unfinished placeholder text and duplicate copy, as these hurt your credibility with local homeowners and prevent search engines from ranking your pages.

### 1. Content & Copywriting Fixes
* **Remove All "Lorem Ipsum" Text.** Replace the Latin placeholder copy under *Repairs and Maintenance*, *Our Work*, *Fully Insured*, and nine of your twelve gallery items (*Sed Tempus*, *Ultrices Magna*, etc.). If you don't have twelve completed projects ready to showcase yet, hide the unfinished gallery cards until you have real photos and descriptions.
* **Fix Duplicate Section Descriptions.** *Property Inspections*, *Our Blog*, and *Frequently Asked Questions* all use the exact same generic subheading: *"Learn more about everything to do with houses"*. Give each section a unique description tailored to what the user will actually find when they click.
* **Proofread Typos.** Fix minor spelling and grammar errors to keep the site looking sharp:
  * *"Environmentaly Friendly"* → **Environmentally Friendly**
  * *"amd the MBIE tolerances guide... reportng issues"* → **and the MBIE tolerances guide... reporting issues**
  * *"everytime"* → **every time**
  * *"Lets us know"* → **Let us know**
  * *"Vitek to give an old porch..."* → **Vitex to give an old porch...**

### 2. Local SEO & Trust Signals
* **Highlight Your LBP Credentials Earlier.** Your 22 years of Wellington experience and Licensed Building Practitioner number (`BP166481`) are buried near the bottom under *Why choose us?*. Move your LBP number and trade qualification into the hero banner or top introduction so visitors immediately know you are certified for Restricted Building Work.
* **Target Wellington Suburbs & Services.** Your `<h1>` is just your business name (*Pōneke Building Services*). Update your main heading and service sections to include high-intent local search terms like *"Wellington Renovations, Alterations & Pre-Purchase Property Inspections"*.
* **Upgrade from `.github.io` to a Custom Domain.** Hosting on GitHub Pages is great for speed and cost, but connecting a custom `.co.nz` domain (e.g., `ponekebuildingservices.co.nz`) builds significantly more trust with New Zealand clients and makes your email and branding look established.

### 3. Technical & Structural Tweaks
* **Fix Broken or Unfinished Image Paths.** Several gallery items still point to default template thumbnails (`03.jpg` through `12.jpg`). Ensure every active image has a real photo and descriptive `alt` text (e.g., `alt="Vitex deck replacement in Wellington"`).
* **Add `LocalBusiness` Schema.** Embed JSON-LD structured data in your `<head>` specifying your business name, Wellington service area, phone number, and LBP credential to help you show up in local Google searches.
* **Clarify Service Calls-to-Action.** Change generic *"Learn More"* buttons to action-oriented text like *"View Renovation Services"* or *"Book a Property Inspection"*.
