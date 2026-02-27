<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Settings Guide</h1>
<p>A full explanation of every setting in ROM Scraper and when to use each one.</p>
<hr>
<h2>URL</h2>
<p>The web address of the page you want to scrape. Tips:</p>
<ul>
<li>Use the most specific URL possible — a gallery page rather than a homepage</li>
<li>For Facebook use the <code>/photos</code> tab URL</li>
<li>For Shopify use <code>/collections/all</code> to get all product images</li>
<li>For WordPress use <code>/gallery</code> or specific category pages</li>
</ul>
<hr>
<h2>Output Directory</h2>
<p>Where your downloaded files are saved. Click <strong>Browse</strong> to choose a folder. It's recommended to create a new folder per client or per scrape job to keep things organized.</p>
<hr>
<h2>Date Range (From / To)</h2>
<p>Filters files by their last-modified date on the server. Useful when you only want content from a specific time period.</p>
<ul>
<li>Leave both blank to download everything regardless of date</li>
<li>Enter just a <strong>From</strong> date to get everything after that point</li>
<li>Enter just a <strong>To</strong> date to get everything before that point</li>
<li>Format: <code>YYYY-MM-DD</code> or just a year like <code>2023</code></li>
</ul>
<blockquote>
<p>Note: Not all servers provide date information. When date data isn't available the file passes through the filter automatically.</p>
</blockquote>
<hr>
<h2>Content Types</h2>
<p>Checkboxes that filter what kind of files get downloaded.</p>

Type | File Extensions
-- | --
Images | jpg, jpeg, png, webp, gif, svg, avif, bmp
Videos | mp4, mov, webm, avi, mkv
Documents | pdf, docx, doc, xlsx, pptx
Audio | mp3, wav, ogg, flac, aac
HTML | html, htm
CSS / JS | css, js
Fonts | woff, woff2, ttf, otf, eot
All Files | Everything regardless of type


<hr>
<h2>Options</h2>
<h3>Deduplicate</h3>
<p>Skips files that appear to be identical to one already downloaded in the same session. Recommended to keep this <strong>on</strong>.</p>
<h3>Follow Links</h3>
<p>When enabled, the scraper follows hyperlinks found on the page and scrapes those pages too (up to your Crawl Depth setting).</p>
<h3>Flat Structure</h3>
<p>Saves all files into a single folder rather than recreating the website's folder structure.</p>
<hr>
<h2>Session Cookies</h2>
<p>Used for platforms that require login (Facebook, Instagram, Twitter).</p>
<ul>
<li><strong>Use Session Cookies</strong> — toggle this on to enable cookie mode</li>
<li><strong>Platform</strong> — select which platform you're scraping</li>
<li>Fill in the cookie values for the selected platform</li>
</ul>
<p>See <a href="https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Facebook">Scraping Facebook</a> and <a href="https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Instagram">Scraping Instagram</a> for detailed cookie instructions.</p></body></html><!--EndFragment-->
</body>
</html># Settings Guide

A full explanation of every setting in ROM Scraper and when to use each one.

---

## URL

The web address of the page you want to scrape. Tips:
- Use the most specific URL possible — a gallery page rather than a homepage
- For Facebook use the `/photos` tab URL
- For Shopify use `/collections/all` to get all product images
- For WordPress use `/gallery` or specific category pages

---

## Output Directory

Where your downloaded files are saved. Click **Browse** to choose a folder. It's recommended to create a new folder per client or per scrape job to keep things organized.

---

## Date Range (From / To)

Filters files by their last-modified date on the server. Useful when you only want content from a specific time period.

- Leave both blank to download everything regardless of date
- Enter just a **From** date to get everything after that point
- Enter just a **To** date to get everything before that point
- Format: `YYYY-MM-DD` or just a year like `2023`

> Note: Not all servers provide date information. When date data isn't available the file passes through the filter automatically.

---

## Content Types

Checkboxes that filter what kind of files get downloaded.

| Type | File Extensions |
|---|---|
| Images | jpg, jpeg, png, webp, gif, svg, avif, bmp |
| Videos | mp4, mov, webm, avi, mkv |
| Documents | pdf, docx, doc, xlsx, pptx |
| Audio | mp3, wav, ogg, flac, aac |
| HTML | html, htm |
| CSS / JS | css, js |
| Fonts | woff, woff2, ttf, otf, eot |
| All Files | Everything regardless of type |

For most scrape jobs you only need **Images** checked.

---

## Crawl Settings

### Crawl Depth
How many levels of links to follow from the starting URL.

| Value | Behavior |
|---|---|
| 0 | Only scrapes the exact URL you entered |
| 1 | Scrapes the URL + any pages it links to |
| 2 | Scrapes two levels deep |

**Recommended:** Keep at `0` or `1`. Higher values can result in thousands of pages being visited.

### Delay (seconds)
How long to wait between each file download. Prevents getting blocked by servers that detect rapid automated requests.

| Platform | Recommended Delay |
|---|---|
| WordPress / Squarespace | 0–0.5s |
| Shopify | 0.5–1s |
| Facebook | 2s |
| Instagram | 2–3s |
| Twitter | 1–2s |

### Max Files
The maximum number of files to download before stopping. Acts as a safety limit.

- Start with `50` when testing a new site
- Increase to `200–500` for full migrations
- Set to `9999` to download everything (use with caution)

### Timeout (seconds)
How long to wait for a slow server to respond before skipping a file. Default `10` is fine for most sites. Increase to `20-30` for very slow servers.

### Threads
How many files to download simultaneously. Higher = faster but more likely to trigger rate limiting.

| Situation | Recommended |
|---|---|
| Social media | 1 |
| Standard websites | 2–3 |
| Fast servers | 4–5 |

---

## Options

### Deduplicate
Skips files that appear to be identical to one already downloaded in the same session. Recommended to keep this **on**.

### Follow Links
When enabled, the scraper follows hyperlinks found on the page and scrapes those pages too (up to your Crawl Depth setting).

### Flat Structure
Saves all files into a single folder rather than recreating the website's folder structure.

---

## Session Cookies

Used for platforms that require login (Facebook, Instagram, Twitter).

- **Use Session Cookies** — toggle this on to enable cookie mode
- **Platform** — select which platform you're scraping
- Fill in the cookie values for the selected platform

See [[Scraping Facebook](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Facebook)](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Facebook) and [[Scraping Instagram](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Instagram)](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Instagram) for detailed cookie instructions.