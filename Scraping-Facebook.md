<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Scraping Facebook</h1>
<p>Facebook blocks anonymous scraping so AFJORD Scraper uses your browser session cookies to log in as you and download content. Your credentials are never stored — cookies are only held in memory while the app is open.</p>
<hr>
<h2>Before You Start</h2>
<ul>
<li>You must be logged into Facebook in <strong>Google Chrome</strong></li>
<li>You need the <strong>EditThisCookie</strong> Chrome extension (optional but helpful) — or you can copy cookies manually from Chrome DevTools</li>
<li>Your cookies expire after a few weeks — if scraping stops working, refresh them</li>
</ul>
<hr>
<h2>Step 1 — Get Your Facebook Cookies</h2>
<h3>Method A — Chrome DevTools (no extension needed)</h3>
<ol>
<li>Open <strong>Chrome</strong> and go to <a href="https://facebook.com/">facebook.com</a></li>
<li>Make sure you are logged in</li>
<li>Press <strong>F12</strong> to open DevTools</li>
<li>Click the <strong>Application</strong> tab at the top</li>
<li>In the left panel expand <strong>Cookies</strong> → click <strong>https://www.facebook.com</strong></li>
<li>Find each of these cookies and copy their <strong>Value</strong>:</li>
</ol>

Cookie Name | What It Is
-- | --
c_user | Your Facebook user ID
xs | Your session token
datr | Device token
fr | Tracking token


<hr>
<h2>Step 4 — Start the Scrape</h2>
<ol>
<li>Click <strong>Browse</strong> and choose your output folder</li>
<li>Click <strong>Start Scrape</strong></li>
<li>You'll see in the log:
<ul>
<li><code>Launching headless browser</code> — normal, takes a few seconds</li>
<li><code>Injecting X session cookies</code> — confirms cookies are loaded</li>
<li><code>Navigating to: [url]</code> — browser is loading the page</li>
<li><code>Scrolling to reveal lazy-loaded images</code> — loading all photos</li>
<li><code>Found X image URLs</code> — discovery complete, downloading begins</li>
</ul>
</li>
<li>Files appear in the results table as they download</li>
</ol>
<hr>
<h2>Troubleshooting Facebook</h2>
<p><strong>"Redirected to login page — cookies may be expired"</strong>
Your cookies have expired. Repeat Step 1 to get fresh cookies and re-enter them.</p>
<p><strong>"Found 0 image URLs"</strong></p>
<ul>
<li>Make sure you are using the <code>/photos</code> tab URL, not just the main page</li>
<li>Try scrolling the page manually in Chrome first to make sure photos load</li>
<li>Check that your cookies are correct</li>
</ul>
<p><strong>Downloads failing after finding images</strong>
This can happen if Facebook's CDN detects unusual activity. Add a longer delay (3-4 seconds) and try again.</p></body></html><!--EndFragment-->
</body>
</html>

# Scraping Facebook

Facebook blocks anonymous scraping so AFJORD Scraper uses your browser session cookies to log in as you and download content. Your credentials are never stored — cookies are only held in memory while the app is open.

---

## Before You Start

- You must be logged into Facebook in **Google Chrome**
- You need the **EditThisCookie** Chrome extension (optional but helpful) — or you can copy cookies manually from Chrome DevTools
- Your cookies expire after a few weeks — if scraping stops working, refresh them

---

## Step 1 — Get Your Facebook Cookies

### Method A — Chrome DevTools (no extension needed)
1. Open **Chrome** and go to [[facebook.com](https://facebook.com/)](https://facebook.com)
2. Make sure you are logged in
3. Press **F12** to open DevTools
4. Click the **Application** tab at the top
5. In the left panel expand **Cookies** → click **https://www.facebook.com**
6. Find each of these cookies and copy their **Value**:

| Cookie Name | What It Is |
|---|---|
| `c_user` | Your Facebook user ID |
| `xs` | Your session token |
| `datr` | Device token |
| `fr` | Tracking token |

### Method B — [EditThisCookie](https://chrome.google.com/webstore/detail/editthiscookie) Extension
1. Install [EditThisCookie](https://chrome.google.com/webstore/detail/editthiscookie) from the Chrome Web Store
2. Go to [[facebook.com](https://facebook.com/)](https://facebook.com) while logged in
3. Click the EditThisCookie icon in your toolbar
4. Click the **Export** button (looks like a box with an arrow)
5. It copies the cookies as JSON to your clipboard

---

## Step 2 — Configure AFJORD Scraper

1. Open AFJORD Scraper
2. Click the **Facebook** preset in the left sidebar
3. This fills in the URL format — replace `pagename` with the actual Facebook page username
   - Example: `https://www.facebook.com/ryansoutdoormedia/photos`
4. Scroll down to the **Session Cookies** card
5. Make sure **Use Session Cookies** is toggled **on**
6. Make sure **Facebook** is selected in the platform dropdown
7. Paste each cookie value into the matching field:
   - `c_user` → paste your c_user value
   - `xs` → paste your xs value
   - `datr` → paste your datr value
   - `fr` → paste your fr value

---

## Step 3 — Recommended Settings for Facebook

| Setting | Recommended Value |
|---|---|
| Crawl Depth | 0 |
| Delay | 2 seconds |
| Max Files | 50–200 |
| Timeout | 15 seconds |
| Content Types | Images only |
| Deduplicate | On |

---

## Step 4 — Start the Scrape

1. Click **Browse** and choose your output folder
2. Click **Start Scrape**
3. You'll see in the log:
   - `Launching headless browser` — normal, takes a few seconds
   - `Injecting X session cookies` — confirms cookies are loaded
   - `Navigating to: [url]` — browser is loading the page
   - `Scrolling to reveal lazy-loaded images` — loading all photos
   - `Found X image URLs` — discovery complete, downloading begins
4. Files appear in the results table as they download

---

## Troubleshooting Facebook

**"Redirected to login page — cookies may be expired"**
Your cookies have expired. Repeat Step 1 to get fresh cookies and re-enter them.

**"Found 0 image URLs"**
- Make sure you are using the `/photos` tab URL, not just the main page
- Try scrolling the page manually in Chrome first to make sure photos load
- Check that your cookies are correct

**Downloads failing after finding images**
This can happen if Facebook's CDN detects unusual activity. Add a longer delay (3-4 seconds) and try again.