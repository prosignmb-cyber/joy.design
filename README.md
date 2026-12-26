# Jay — Joy Bappan Portfolio

A responsive multi-page portfolio website for a graphic and brand identity designer. Built with HTML5, CSS3 and vanilla JavaScript. No framework, build step or package install is required.

## Run locally

1. Extract the project folder.
2. Open the folder in VS Code.
3. Start **Live Server** from `index.html` (or serve the folder using any static web server).
4. Visit the local URL shown by Live Server.

You can also open `index.html` directly in a browser, but a local server is recommended for consistent navigation and testing.

## Pages

- `index.html` — Home
- `work.html` — Searchable, filterable project gallery
- `services.html` — Eight design services
- `about.html` — Designer profile
- `process.html` — Discover, Strategize, Design, Deliver
- `contact.html` — Validated project enquiry form
- `project.html?project=northstar-identity` — Dynamic case study page (six demo case studies)

## Personalize before publishing

### 1. Contact email / form service

Open `assets/js/site.js` and edit the `CONFIG` object near the top:

```js
const CONFIG = {
  contactEmail: 'your-email@example.com',
  formEndpoint: '', // Optional: https://formspree.io/f/your-form-id
  siteUrl: 'https://example.com'
};
```

- Replace `contactEmail` with the address you want enquiries sent to.
- Leave `formEndpoint` blank to use the visitor's default email app (`mailto`).
- To receive submissions directly, create a form with a service such as Formspree and paste its endpoint into `formEndpoint`. The form uses a standard `FormData` POST request.
- The visible contact email link and footer email are populated from `CONFIG.contactEmail` automatically.

### 2. Portrait and project imagery

No personal photo or project files were attached to the build request. The current imagery is sourced from Unsplash and is visibly labelled **Demo image**. Replace each `images.unsplash.com` URL in:

- `index.html` (hero collage and home portrait placeholder)
- `about.html` (portrait placeholder)
- `assets/js/site.js` (`PROJECTS` image, image2 and image3 fields)

For local images, place files in `assets/images/` and use paths such as `assets/images/joy-portrait.jpg`. Use descriptive `alt` text and keep the demo labels until the images have been replaced.

### 3. Project case studies

Edit the `PROJECTS` array in `assets/js/site.js`. Each item includes:

- `slug`, `title`, `category`, `short`, `label`
- `image`, `image2`, `image3`
- `overview`, `client`, `year`, `role`
- `challenge`, `direction`, `steps`, `colours`, `fonts`, `outcome`

The included project entries are **self-initiated demo concepts**, not real client work. Replace the descriptions and client fields with accurate, approved details. Do not publish sample details as real project facts.

To add or remove categories, edit the `category` values in `PROJECTS`. The Work page filter chips are generated automatically from the project data.

### 4. Language support

The site includes English and Bangla (বাংলা) UI translations. Add more language dictionaries to the `I18N` object in `assets/js/site.js` to support additional languages. This is an offline dictionary-based selector, not an automatic machine-translation service; a third-party translation API would be needed for arbitrary on-demand translations.

### 5. Branding and SEO

- The header/footer wordmark is `Jay` and is rendered by `renderHeader()` / `renderFooter()` in `assets/js/site.js`.
- Update page titles and meta descriptions in each HTML file when your final positioning and copy are ready.
- Replace `example.com` in `sitemap.xml`, `robots.txt`, and `CONFIG.siteUrl` with your actual domain.
- The included favicon is `assets/images/favicon.svg`.

## Features

- White theme by default; light/dark selection is remembered in `localStorage`.
- Liquid-glass sticky header and mobile bottom tab bar.
- Responsive layout from 320px upward, including reduced-motion support.
- Work filters and live project search.
- Dynamic project detail page with case study content, gallery, palette and typefaces.
- Contact form validation with `mailto` fallback or optional form endpoint.
- English / Bangla UI language selector with an extensible translation dictionary.
- SEO-friendly titles, descriptions, Open Graph basics, `robots.txt` and `sitemap.xml`.

## Browser / network notes

- Google Fonts and demo images load from external services. An internet connection is needed for those remote assets. To make the site fully self-contained, download licensed image assets and use local font files or system fallbacks.
- The contact form does not silently send anywhere: without a configured `formEndpoint`, it opens the visitor's email app.
- No analytics, client names, awards, testimonial quotes or performance statistics have been fabricated. Replace all demo copy and visuals with verified portfolio material.
