<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Scraping Instagram</h1>
<p>Like Facebook, Instagram requires session cookies to access content. The process is very similar but uses different cookie names.</p>
<hr>
<h2>Before You Start</h2>
<ul>
<li>You must be logged into Instagram in <strong>Google Chrome</strong></li>
<li>Instagram is stricter than Facebook about automated access — always use a delay of at least 2 seconds</li>
<li>Cookies expire after a few weeks</li>
</ul>
<hr>
<h2>Step 1 — Get Your Instagram Cookies</h2>
<ol>
<li>Open <strong>Chrome</strong> and go to <a href="https://instagram.com/">instagram.com</a></li>
<li>Make sure you are logged in</li>
<li>Press <strong>F12</strong> to open DevTools</li>
<li>Click the <strong>Application</strong> tab</li>
<li>In the left panel expand <strong>Cookies</strong> → click <strong>https://www.instagram.com</strong></li>
<li>Find each of these cookies and copy their <strong>Value</strong>:</li>
</ol>

Cookie Name | What It Is
-- | --
sessionid | Your login session
csrftoken | Security token
ds_user_id | Your Instagram user ID


<blockquote>
<p>⚠️ Instagram is aggressive about rate limiting. Always use a delay of at least 2 seconds. If you get errors, increase to 3-4 seconds and reduce Max Files.</p>
</blockquote>
<hr>
<h2>Step 4 — Start the Scrape</h2>
<ol>
<li>Click <strong>Browse</strong> and choose your output folder</li>
<li>Click <strong>Start Scrape</strong></li>
<li>The headless browser will load the profile page and scroll to reveal posts</li>
<li>Images are extracted and downloaded automatically</li>
</ol>
<hr>
<h2>Tips for Instagram</h2>
<ul>
<li>Instagram loads content in batches as you scroll — the scraper handles this automatically</li>
<li>Stories and Reels may not be accessible depending on privacy settings</li>
<li>Private accounts require the logged-in account to be following them</li>
<li>If a profile has thousands of posts, set Max Files to a reasonable number and run multiple sessions</li>
</ul>
<hr>
<h2>Troubleshooting Instagram</h2>
<p><strong>"Redirected to login page"</strong>
Cookies have expired. Get fresh cookies from Chrome and re-enter them.</p>
<p><strong>Very few images found</strong>
Instagram heavily throttles requests. Try reducing Max Files to 25 and increasing delay to 3 seconds.</p>
<p><strong>Images downloading but very small file sizes</strong>
You may be getting thumbnails instead of full resolution. This is a limitation of how Instagram serves content to scrapers — the full resolution versions require direct interaction with individual posts.</p></body></html><!--EndFragment-->
</body>
</html>

# Scraping Instagram

Like Facebook, Instagram requires session cookies to access content. The process is very similar but uses different cookie names.

---

## Before You Start

- You must be logged into Instagram in **Google Chrome**
- Instagram is stricter than Facebook about automated access — always use a delay of at least 2 seconds
- Cookies expire after a few weeks

---

## Step 1 — Get Your Instagram Cookies

1. Open **Chrome** and go to [[instagram.com](https://instagram.com/)](https://instagram.com)
2. Make sure you are logged in
3. Press **F12** to open DevTools
4. Click the **Application** tab
5. In the left panel expand **Cookies** → click **https://www.instagram.com**
6. Find each of these cookies and copy their **Value**:

| Cookie Name | What It Is |
|---|---|
| `sessionid` | Your login session |
| `csrftoken` | Security token |
| `ds_user_id` | Your Instagram user ID |

---

## Step 2 — Configure AFJORD Scraper

1. Open AFJORD Scraper
2. Click the **Instagram** preset in the left sidebar
3. Replace the example URL with the actual Instagram profile URL
   - For a profile's posts: `https://www.instagram.com/username/`
   - For tagged posts: `https://www.instagram.com/username/tagged/`
4. Scroll down to **Session Cookies**
5. Toggle **Use Session Cookies** on
6. Select **Instagram** from the platform dropdown
7. Paste each cookie value into the matching field

---

## Step 3 — Recommended Settings for Instagram

| Setting | Recommended Value |
|---|---|
| Crawl Depth | 0 |
| Delay | 2–3 seconds |
| Max Files | 25–100 |
| Timeout | 15 seconds |
| Content Types | Images only |
| Deduplicate | On |

> ⚠️ Instagram is aggressive about rate limiting. Always use a delay of at least 2 seconds. If you get errors, increase to 3–4 seconds and reduce Max Files.

---

## Step 4 — Start the Scrape

1. Click **Browse** and choose your output folder
2. Click **Start Scrape**
3. The headless browser will load the profile page and scroll to reveal posts
4. Images are extracted and downloaded automatically

---

## Tips for Instagram

- Instagram loads content in batches as you scroll — the scraper handles this automatically
- Stories and Reels may not be accessible depending on privacy settings
- Private accounts require the logged-in account to be following them
- If a profile has thousands of posts, set Max Files to a reasonable number and run multiple sessions

---

## Troubleshooting Instagram

**"Redirected to login page"**  
Cookies have expired. Get fresh cookies from Chrome and re-enter them.

**Very few images found**  
Instagram heavily throttles requests. Try reducing Max Files to 25 and increasing delay to 3 seconds.

**Images downloading but very small file sizes**  
You may be getting thumbnails instead of full resolution. This is a limitation of how Instagram serves content to scrapers — the full resolution versions require direct interaction with individual posts.