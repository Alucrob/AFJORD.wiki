# Troubleshooting

Common issues and how to fix them.

---

## "Found 0 asset URLs on page"

The scraper loaded the page but couldn't find any images.

**Possible causes and fixes:**

- **Wrong URL** — Make sure you're using the right page. For Facebook use the `/photos` tab. For Shopify use `/collections/all`. For WordPress use a gallery or media page rather than the homepage.
- **JavaScript-rendered page without cookies** — Some sites load images via JavaScript. Enable **Session Cookies** mode even if you don't need to log in — this activates the headless browser which can handle JS-rendered pages.
- **Page requires login** — You need session cookies. See [[Scraping Facebook](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Facebook)](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Facebook) or [[Scraping Instagram](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Instagram)](https://github.com/Alucrob/Rom-Scraper/wiki/Scraping-Instagram).
- **Site blocks scrapers** — Try adding a delay and reducing threads to 1.

---

## "Redirected to login page — cookies may be expired"

Your session cookies have expired or are incorrect.

**Fix:**
1. Open Chrome and log into the platform
2. Press F12 → Application → Cookies
3. Copy the fresh cookie values
4. Re-enter them in ROM Scraper's Session Cookies fields
5. Try again

Facebook cookies typically last 2-4 weeks. Instagram cookies can expire sooner.

---

## SSL Errors / Download Failures

You see errors like `SSL routines` or `SSLV3_ALERT_CLOSE_NOTIFY` in the log.

**Fix:** This happens when downloading from Facebook/Instagram CDN without proper browser context. Make sure:
- Session cookies are enabled
- You are using the correct platform preset
- Your cookies are fresh and valid

The headless browser mode handles SSL correctly — errors here usually mean cookies have expired.

---

## Downloads Are Very Slow

**Possible causes:**
- High delay setting — reduce if you're on a non-social-media site
- Server is throttling — increase delay to reduce pressure on the server
- Large files — normal, nothing to fix
- Too many threads — reduce to 1-2

---

## App Won't Open / Crashes on Launch

1. Try restarting your computer
2. Check if an update is available — outdated versions may have bugs
3. Contact your team lead

---

## Files Downloaded But Images Look Wrong / Corrupted

- File may have been partially downloaded — delete and try again
- Server may have sent an error page instead of an image — check file size, corrupt files are usually very small (under 5KB)
- ROM Scraper automatically skips files under 3KB for this reason — if you're still seeing bad files they may be slightly larger error pages

---

## "Max files limit reached" — But I Need More

Increase the **Max Files** setting in the configuration panel before starting the scrape. There is no hard maximum — set it as high as you need.

---

## Getting a Blank White Screen on Launch

This can happen if the app update partially downloaded. 

**Fix:**
1. Uninstall ROM Scraper from Windows Settings → Apps
2. Download the latest installer from the [[Releases page](https://github.com/Alucrob/Rom-Scraper/releases)](https://github.com/Alucrob/Rom-Scraper/releases)
3. Reinstall

---

## Cookie Values — Where Exactly Do I Find Them?

1. Open Chrome
2. Go to the website and make sure you're logged in
3. Press **F12**
4. Click **Application** tab (you may need to click the `>>` arrow to find it)
5. In the left panel click **Cookies** then click the website URL underneath it
6. You'll see a table — find the cookie by name in the **Name** column
7. The value is in the **Value** column — click the row to see the full value at the bottom

---

## Still Having Issues?

Contact your team lead with a screenshot of the activity log from the bottom of the ROM Scraper window. The log shows exactly what the scraper attempted and where it failed.