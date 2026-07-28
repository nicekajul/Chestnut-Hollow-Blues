# chestnuthollowblues.com

Author website for **Chestnut Hollow Blues: Adventures of an Illegitimate Child** by Raymond Edward Janifer, PhD (Archway Publishing, September 2025).

Plain static HTML/CSS with a few lines of progressive-enhancement JS (mobile nav, scroll reveal). No build step, no dependencies. The site works fully with JavaScript disabled, and all animation (hero entrance, scroll reveal, hover lifts, cross-page view transitions) respects `prefers-reduced-motion`.

The author interview (YouTube) is embedded on the About page (`/about#interview`) and linked from Home and News.

Design is drawn from the cover art: dusty court teal, deep slate green, cream block type (Oswald), with a muted brick accent for CTAs. The home hero uses the cover as a blurred full-bleed backdrop with a CSS-only 3D book mockup.

## Deploying (Vercel via GitHub)

1. Push this repo to GitHub.
2. In Vercel: **Add New Project → Import** the repo.
3. Framework preset: **Other**. Leave build command and output directory **empty** (it's already static).
4. Add the custom domain `chestnuthollowblues.com` in the Vercel project settings.

`vercel.json` already configures clean URLs (`/book` instead of `/book.html`), caching, and security headers.

### Previewing locally

Internal links are extensionless (clean URLs), so use a server that supports them:

```
npx serve
```

## Remaining placeholders

Search the project for `PLACEHOLDER` — every spot is marked. The list:

| Placeholder | Where | What to do |
|---|---|---|
| Full bio | `about.html` | Replace the marked paragraph. |
| Excerpt | `book.html` | Replace the marked blockquote text. |
| Everand/Scribd link | `book.html` | Replace the "pending" div with the button markup in the adjacent comment. |
| Review quotes ×2 | `index.html` | Replace quote text and attribution. |
| Contact form backend | `contact.html` | Create a free form at [formspree.io](https://formspree.io), replace `YOUR_FORM_ID` in the form's `action`, and delete the placeholder notice paragraph. |
| Author email | `contact.html` | Replace the placeholder with the mailto link in the adjacent comment. |
| Newsletter signup | `contact.html` | Paste a Mailchimp/Buttondown embed, or delete the section. |
| Upcoming event | `news.html` | Replace or remove the marked news item. |

## Adding a news item

Open `news.html`, copy the commented `<article>` template inside the `news-list` div, paste it at the **top** of the list, and edit the date, title, and text. Commit and push — Vercel redeploys automatically.

## Structure

```
index.html        Home — full-viewport hero, intro, review quotes
book.html         Synopsis, themes, excerpt, ISBNs, buy links
about.html        Author bio + headshot (Person schema)
news.html         News & events list
contact.html      Contact form + newsletter placeholder
404.html          Not-found page (Vercel serves it automatically)
css/style.css     All styles; palette in :root custom properties
js/main.js        Mobile nav toggle + scroll reveal (site works without it)
fonts/            Self-hosted Oswald + Source Serif 4 (woff2)
images/           Cover, headshot, hero backdrop (webp + jpg), icons, OG image
assets/           Original source images (not referenced by the site)
sitemap.xml       Update if pages are added/removed
vercel.json       Clean URLs, caching, security headers
```

## Regenerating images

Derived images were produced with sharp (`npx sharp-cli`): cover at 640w, hero backdrop at 900w/low quality (it gets blurred anyway), headshot at 660w, each as WebP + JPG fallback. If you swap source art in `assets/`, re-run the same conversions.
