# Updating the Kulumbuluka website

Upload everything in this folder to the root of your GitHub repository, then turn on GitHub Pages
(Settings > Pages > Deploy from a branch > main > / (root)). `index.html` is the home page.

## Adding a poster
1. Put the image in `assets/posters/` (a .webp or .jpg under 300 KB loads fastest).
2. Open `portfolio.json` and add a block inside `"posters"`, after a comma:

    {
      "title": "Sports Day",
      "category": "events",
      "image": "assets/posters/sports-day.webp",
      "alt": "Sports Day poster with children running"
    }

- `category` must be one of the keys in `"posterCategories"` (admissions, events, fees). To add a new group, add it there first.
- Optional: `"thumb"` (a smaller copy for the grid) and `"home": true` (shows it in the poster wall on the home page; the first 4 marked are used).

## Adding a website
1. Put the website's .html file in the `portfolio/` folder.
2. Add a block inside `"websites"`:

    {
      "title": "Where every child learns.",
      "description": "One or two sentences about the design.",
      "url": "portfolio/my-school.html",
      "address": "myschool.example",
      "colors": ["#0a1f44", "#ffc93c"],
      "colorNames": "navy and yellow"
    }

- Optional: `"feature": true` makes a card wide (use it for one site only).

## Removing something
Delete its block from `portfolio.json`. Mind the commas between blocks: every block except the last ends with `,`.

## If a change does not show
- A comma or quote mistake makes the site fall back to its built-in list. Paste the file into jsonlint.com to find the mistake.
- GitHub takes about a minute to publish. Refresh with Ctrl+F5.
- Opening index.html by double-click always shows the built-in list, not your edits. Edits show once it is on GitHub Pages
  (or when previewed with a local server).

## WhatsApp number
The contact form and the "Chat on WhatsApp" buttons use 260761789024 (0761 789 024). To change it,
search index.html for 260761789024 and replace it everywhere.


---

## Search Console (one time)
1. Open search.google.com/search-console and add a property of type "URL prefix": `https://kulumbuluka.github.io/`
2. Choose the "HTML tag" method and copy the `content="..."` value Google shows.
3. In `index.html`, find the commented `google-site-verification` line near the top, delete the comment marks and paste your value. Upload the file, wait a minute, then press Verify.
4. Sitemaps > type `sitemap.xml` > Submit.
5. URL inspection > paste each important address (home, /insights/, each article) > Request indexing.

## Site layout (this version)
Every section is now a real page: `/insights/`, `/insights/<article>/`, `/topic/<topic>/`, `/designs/`, `/portfolio/`, `/privacy/`.
The repository must be named `kulumbuluka.github.io` so the site lives at the root address.
`portfolio.json` still controls the poster grid and website previews exactly as described above.

## Adding an article
Each article is its own folder: `insights/<url-name>/index.html`. Copy an existing article folder, change the text, then
add the article to `insights/index.html`, its topic page, `sitemap.xml` and `feed.xml`. Or send the text to Claude and ask for the finished page and updated lists.
