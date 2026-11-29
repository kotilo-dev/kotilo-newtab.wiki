# Privacy and FAQ

## Privacy in short

- No account, no analytics, no ads.
- Your bookmarks, to-dos, notes and settings stay in your browser (and in your browser's own sync, if you use it).
- The page contacts only the public services it needs: Open-Meteo for weather, Nager.Date for holidays, currency-api for rates, BrainyQuote's daily feed for the quote, Wikimedia Commons for the picture of the day, and the news feeds and Finnhub or TEFAS only if you add them.

Full policy: [PRIVACY.md](https://github.com/kotilo-dev/kotilo-newtab/blob/main/PRIVACY.md) · https://kotilo.dev/newtab/privacy/

## Why does the extension ask for these permissions?

| Permission | Used for |
|---|---|
| Bookmarks | Showing and editing your bookmarks in the sidebar; saved sessions |
| Tabs, Sessions | Searching open tabs, recently closed tabs, saving sessions |
| Top sites | The top sites list |
| Favicon (Chrome only) | Site icons next to bookmarks, from the browser's own icon cache |
| Search | Web search with your browser's default search engine |
| Geolocation | Weather for where you are (you can type a city instead) |
| Storage, unlimited storage | Settings, to-dos, notes and your wallpapers |
| Notifications, alarms | The Pomodoro timer's end-of-session notice |
| Access to a single site | Asked only when you add a news feed, a Finnhub key or TEFAS |

## FAQ

**Can I get my browser's normal new tab page back?**
Disable or remove the extension in your browser's extensions page.

**The weather is for the wrong place.**
Click the place name on the Weather card and type your city, or press **Auto**.

**The Recently closed list is empty or has no titles.**
It needs the browser's sessions and tabs permissions. In Chrome, open `chrome://extensions` and press ↻ on Kotilo New Tab after an update.

**A news feed says "needs permission".**
Press the message or **Allow access to …** to grant access to that site.

**Does the picture of the day cost anything or track me?**
No. The page downloads the image from Wikimedia's servers once a day and caches it.

**Something is broken or missing.**
Please open an [issue on GitHub](https://github.com/kotilo-dev/kotilo-newtab/issues).
