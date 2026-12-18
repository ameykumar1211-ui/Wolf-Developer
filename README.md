# Wolf Developer JG — Founders

Wolf Developer JG ke founder **Ameykumar Ramesh Gujar** hain aur co-founder **Vedant Rajendra Jadhav** hain.

| Naam | Role | Profile |
| --- | --- | --- |
| Ameykumar Ramesh Gujar | Founder | [Ameykumar ka profile](https://www.wolfdeveloper.online/founders#ameykumar-gujar) |
| Vedant Rajendra Jadhav | Co-founder | [Vedant ka profile](https://www.wolfdeveloper.online/founders#vedant-jadhav) |

[Homepage](https://www.wolfdeveloper.online/) ke **Meet the pack** section mein dono ke naam, roles aur profile links hain. [Meet the founders](https://www.wolfdeveloper.online/founders) ek alag HTML page hai. Dono pages ke JSON-LD mein `Organization.founder` ke andar dono founders ke `Person` records hain.

## GitHub aur Vercel par update kaise karein

**Sabse pehle file ka title check karo.** Agar `index.html` kholne par **Meet the founders** dikhta hai, toh uski jagah `founders/index.html` hai. Use root ke `index.html` par upload karne se homepage replace ho jayega.

| File ya folder | Kaam |
| --- | --- |
| `index.html` | Main homepage, jahan **Websites that win clients.** aur WOLF animation dikhte hain |
| `founders/index.html` | Dono founders ke profiles wala page |
| `studio.css`, `static.css`, `founders.css` | Homepage, bina JavaScript wale view aur Founders page ki styling |
| `assets/`, `js/`, `favicon.png` | Images, fonts, animation files, scripts aur site icon |
| `vercel.json`, `robots.txt`, `sitemap.xml` | Hosting settings, crawler rules aur public URLs |
| `licenses/` | Fonts aur libraries ke license notices |

1. **Sirf Founders page update karna hai?** `founders/index.html` update karo. Agar uski styling, scripts ya images bhi badli hain, toh unki matching files bhi same paths par upload karo. Homepage ka `index.html` waise hi rakho.
2. **Puri site deploy karni hai?** Table mein diye gaye files aur folders ko Vercel project ki root directory mein rakho. Folder structure same rakho. Agar files ZIP mein hain, toh pehle extract karo.
3. Existing `vercel.json` mein `"cleanUrls": true` aur `"trailingSlash": false` merge karo. Baaki headers aur redirects preserve karo. Check karo ki koi catch-all rewrite `/founders` ko homepage par na bheje.
4. `robots.txt` ke existing rules aur `sitemap.xml` ke baaki valid URLs preserve karo. Dono files mein website ke liye `https://www.wolfdeveloper.online` use karo.
5. Changes GitHub par commit aur push karo. Vercel deployment complete hone ke baad neeche diye gaye checks karo.

## Deployment ke baad

- [ ] [Homepage](https://www.wolfdeveloper.online/) par black hole, blue cloth reveal aur gold WOLF lettering check karo. Mobile aur desktop par portfolio ke slides aur counter bhi check karo.
- [ ] [Founders page](https://www.wolfdeveloper.online/founders) ko seedha open karke refresh karo. **Meet the founders**, dono full names aur sahi roles dikhne chahiye. JavaScript off karke bhi names aur roles padh paane chahiye.
- [ ] Homepage se dono profile links kholo. Har link sahi founder ke card tak jaana chahiye.
- [ ] [Sitemap](https://www.wolfdeveloper.online/sitemap.xml) mein homepage aur `/founders` ke URLs check karo. [robots.txt](https://www.wolfdeveloper.online/robots.txt) mein isi sitemap ka link hona chahiye.

## Google Search Console

1. [Google Search Console](https://search.google.com/search-console) mein `wolfdeveloper.online` ki Domain property ya `https://www.wolfdeveloper.online/` ki URL-prefix property select karo.
2. **URL Inspection** mein pehle homepage aur phir `https://www.wolfdeveloper.online/founders` inspect karo. Dono URLs ke liye **Test Live URL** chalao.
3. Agar koi error dikhe, toh use fix karke dobara test karo. Page indexing ke liye available ho toh **Request Indexing** select karo.
4. **Sitemaps** mein [sitemap.xml](https://www.wolfdeveloper.online/sitemap.xml) submit karo aur uska status check karo.

## Google Search aur AI Mode

Dono pages par naam, roles aur profile links consistent rakhne se visitors aur search engines ko founder information samajhne mein madad milti hai. Google kab recrawl karega, page index hoga ya nahi, aur “wolf developer jg founder” ke liye AI Mode mein kya dikhega, yeh Google decide karta hai. Baar-baar indexing request bhejne se crawling tez nahi hoti.

## Official references

- [Schema.org — founder](https://schema.org/founder)
- [Google Search — AI features](https://developers.google.com/search/docs/appearance/ai-features)
- [Google Search — Request a recrawl](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)
- [Vercel — cleanUrls](https://vercel.com/docs/project-configuration/vercel-json#cleanurls)
