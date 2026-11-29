<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo-light.png" alt="Kiroku logo" width="220">
  </picture>
</p>

# Kiroku

Track every anime season, rate every episode, write reviews, and keep a watch history. See how many people dropped or paused a show, follow other members, and get a random pick for the day.

Built with plain **HTML, CSS and JavaScript**. There is no build step, no framework and no API key.

## Features

**Track and rate**
- Set each **season** as *Watching*, *Completed*, *Paused* or *Dropped*. Every season has its own cover, synopsis and episode count.
- See what people are doing with each season: community counts from AniList plus Kiroku accounts on the same device.
- Rate every anime and season. The AniList community score and the Kiroku rating (made only of reviews and star ratings saved on the device) are shown side by side and never mixed.
- Write reviews and comments, and add anime to your watchlist.

**Discover**
- **Home** with live *Trending now* and *Top rated* rows.
- **Anime List** that searches, filters by genre and sorts across the whole AniList catalog, 30 titles at a time with a *Load more* button.
- **Schedule** showing which episodes and movies air on any day, in your local time, with a *My list only* filter.
- **Daily Pick**, a random anime suggestion each day.

**Profile and social**
- Letterboxd-style **profile** with a Top 3 anime, plus tabs for Watchlist, Ratings, Reviews and Settings.
- Display name, bio, and an avatar (emoji, colour or an uploaded photo you can crop).
- Change your **username** and your ratings, lists, history, reviews, followers and notifications move with it.
- **People** page: search members by name or @username, follow them, and open their profiles. Followers and following open in a floating window.
- **Notifications** from the bell: new followers, reviews and completed anime from people you follow, and episodes from your list that air today. Pop-up alerts slide in at the top right.
- **History** page with your library by status and a timeline of status changes, ratings, reviews and watchlist actions.

**App touches**
- Light and dark mode, skeleton loading screens, toast messages, and a back-to-top button.
- Mobile-friendly layout, installable as an app (web manifest and icons), and a 404 page for unknown links.
- Saved login support through the browser's password manager.
- Contact form that emails messages instantly without opening a mail app.
- Back up all your data to a file and restore it, clear your history, or delete your account.

## Getting started

Open the project folder with VS Code **Live Server**, or any static file server, and visit the page.

```bash
# for example, with Python
python3 -m http.server 8000
# then open http://localhost:8000
```

## Configuration

**Contact form** – open `js/config.js` and set one of these:

| Option | Use it for |
|---|---|
| `feedbackEmail` | Your email address. Messages are sent to it in the background through the free FormSubmit service. The first message ever sent triggers one activation email to that address; click its link once and every later message arrives instantly. |
| `feedbackUrl` | A Formspree (or similar) endpoint instead of email. |

If both are empty, messages stay on the visitor's own device.

> If you publish this repository publicly, the address in `feedbackEmail` is visible to everyone. Use an address you are happy to share.

**Featured catalog** – to add anime to the featured list used on Home and Daily Pick, add a MyAnimeList ID to the **end** of `MAL_IDS` in `js/data.js` (the number in `myanimelist.net/anime/<id>`). Never reorder or remove existing IDs, because saved ratings point at list positions. Title, cover, synopsis, genres and episodes load from the API.

**Colors** – edit the variables at the top of `css/style.css`.

## Deploy

Kiroku pages use `#/` links, so no server redirect rules are needed.

- **GitHub Pages:** push the project to a repo, then go to *Settings → Pages* and deploy from the `main` branch.
- **Netlify:** drag the project folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **Vercel / Cloudflare Pages:** import the repo, choose the "Other" framework, leave the build command empty, and set the output directory to `.`

## Project structure

```
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── config.js       # contact form settings
│   ├── data.js         # featured catalog (MAL_IDS)
│   ├── utils.js        # helpers
│   ├── account.js      # sign up, login, profile data
│   ├── state.js        # ratings, watchlist, statuses, history
│   ├── components.js   # reusable UI pieces
│   ├── pages.js        # page templates
│   ├── social.js       # people, followers, notifications
│   ├── api.js          # AniList API requests
│   └── app.js          # routing and event handling
├── manifest.webmanifest
├── logo-dark.png · logo-light.png · favicon.png · favicon.ico
├── icon-192.png · icon-512.png · apple-touch-icon.png
├── robots.txt
└── .nojekyll
```

## How the data works

`js/api.js` asks the free [AniList](https://anilist.co) GraphQL API for every ID in `MAL_IDS` in one request. Seasons (cover, synopsis, title, year, episodes and community counts) are worked out when an anime page is opened, by following its sequels. Any anime outside the featured list is saved under its AniList id, so ratings, status, watchlist and history work for every title.

If the API cannot be reached, a banner explains why and the built-in list (without covers) is used.

## Known limits

- Accounts, ratings, reviews, comments, watchlists, followers and notifications are saved in each visitor's own browser (`localStorage`). They are **not shared between people or devices**, so People search only finds accounts created in the same browser. Real cross-device accounts need a backend such as Supabase or Firebase.
- Saved data keeps the old `anibai-` key prefix in `localStorage`, so accounts and ratings made before the rename to Kiroku still work.
- "Airing today" alerts are checked when the site opens and every 5 minutes while it stays open.
- Season labels follow AniList's entries, so a split season such as "Part 2" can appear as its own season.

## Credits

Anime data and images are provided by the [AniList API](https://anilist.co). Kiroku is a fan project and is not affiliated with any studio.
