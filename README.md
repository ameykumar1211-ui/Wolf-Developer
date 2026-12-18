# Wolf Developer JG — Founders

**Ameykumar Ramesh Gujar** is the founder of Wolf Developer JG, and **Vedant Rajendra Jadhav** is the co-founder.

| Name | Role | Profile |
| --- | --- | --- |
| Ameykumar Ramesh Gujar | Founder | [Ameykumar’s profile](https://www.wolfdeveloper.online/founders#ameykumar-gujar) |
| Vedant Rajendra Jadhav | Co-founder | [Vedant’s profile](https://www.wolfdeveloper.online/founders#vedant-jadhav) |

The **Meet the pack** section on the [homepage](https://www.wolfdeveloper.online/) lists both founders’ names, roles, and profile links. [Meet the founders](https://www.wolfdeveloper.online/founders) is a separate HTML page. Both pages include JSON-LD structured data with a `Person` record for each founder under `Organization.founder`.

## Updating the site on GitHub and Vercel

**Check which page you have before uploading.** If you open `index.html` and see **Meet the founders**, save it as `founders/index.html`. Uploading it as `index.html` in the project root will overwrite the homepage.

| File or folder | Purpose |
| --- | --- |
| `index.html` | Homepage with the **Websites that win clients.** headline and WOLF animation |
| `founders/index.html` | Profiles of both founders |
| `studio.css`, `static.css`, `founders.css` | Styles for the homepage, the view with JavaScript disabled, and the Founders page |
| `assets/`, `js/`, `favicon.png` | Images, fonts, animation files, scripts, and site icon |
| `vercel.json`, `robots.txt`, `sitemap.xml` | Hosting settings, crawler rules, and public URLs |
| `licenses/` | License notices for fonts and libraries |

### Choose what to update

- **Founders page only** — Update `founders/index.html`. If its styles, scripts, or images have changed, upload those files to their existing paths. Leave the root `index.html` unchanged.
- **Full website** — Place the files and folders listed above in the Vercel project’s root directory. Keep the folder structure intact. If the files are in a ZIP archive, extract them first.

### Review the configuration and deploy

1. Merge `"cleanUrls": true` and `"trailingSlash": false` into the existing `vercel.json`. Preserve all other headers and redirects. Check that no catch-all rewrite sends `/founders` to the homepage.
2. Preserve the existing rules in `robots.txt` and all other valid URLs in `sitemap.xml`. Use `https://www.wolfdeveloper.online` as the base URL in both files.
3. Commit the changes and push them to GitHub. Once Vercel finishes deploying, run the checks below.

## Post-deployment checklist

- [ ] Open the [homepage](https://www.wolfdeveloper.online/) and check the black hole, blue cloth reveal, and gold WOLF lettering. On both mobile and desktop, confirm that the portfolio counter matches the active slide.
- [ ] Open the [Founders page](https://www.wolfdeveloper.online/founders) directly and refresh it. Confirm that **Meet the founders**, both full names, and the correct roles appear. Check that the names and roles remain readable with JavaScript disabled.
- [ ] Follow both profile links from the homepage. Each link should take you to the correct founder’s card.
- [ ] Check that the [sitemap](https://www.wolfdeveloper.online/sitemap.xml) includes the homepage and `/founders`. Confirm that [robots.txt](https://www.wolfdeveloper.online/robots.txt) links to that sitemap.

## Google Search Console

1. Open [Google Search Console](https://search.google.com/search-console) and select the `wolfdeveloper.online` Domain property or the `https://www.wolfdeveloper.online/` URL-prefix property.
2. Use **URL Inspection** to inspect the homepage and then `https://www.wolfdeveloper.online/founders`. Run **Test Live URL** for each page.
3. Fix any errors and test again. If the page is eligible for indexing, select **Request Indexing**.
4. Under **Sitemaps**, submit [sitemap.xml](https://www.wolfdeveloper.online/sitemap.xml) and check its status.

## Google Search and AI Mode

Consistent names, roles, and profile links help visitors and search engines identify the founders. Google decides when to recrawl the site, whether to index each page, and what AI Mode displays for “wolf developer jg founder.” Repeated indexing requests do not speed up crawling.

## Official references

- [Schema.org — founder](https://schema.org/founder)
- [Google Search — AI features](https://developers.google.com/search/docs/appearance/ai-features)
- [Google Search — Request a recrawl](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)
- [Vercel — cleanUrls](https://vercel.com/docs/project-configuration/vercel-json#cleanurls)
