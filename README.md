# OpenLDES website

The landing website for **OpenLDES**: an open standard for publishing and following data as a stream of events, built on Linked Data Event Streams (LDES).

The site is a single HTML page with four pages inside it, available in **English and Dutch**.

---

## Pages

| Page | What's on it |
|---|---|
| **Home** | What OpenLDES is, why it matters and how it works |
| **Partners** | The Core Members and the Advisory Board, with each partner's role |
| **Documentation & Code** | Links to the technical documentation, the tutorial, the reference guides, GitHub and Docker Hub |
| **Contact** | A contact form, including optional `.png` screenshots |

## Features

- **Two languages:** an **NL | EN** switch at the top right. The first visit follows the browser language, and the choice is remembered.
- **Dark design** with a video banner on every page.
- **Works on every screen:** desktop, tablet and phone, held upright or sideways.
- **No installation or build step:** plain HTML, CSS and JavaScript in one file.

---

## Files

```
openldes.html        the website (rename to index.html when hosting it)
images/              partner logos (.png)
videos/              banner videos (1080p, looping)
   home-1080.mp4
   partners-1080.mp4
   documentation-1080.mp4
   contact-1080.mp4
```

The HTML file must stay next to the `images` and `videos` folders, because the page looks for the logos and videos there.

---

## Viewing the site

**On a computer:** double-click `openldes.html`. It opens in your browser.

**On a phone or tablet:** the site has to be online, since phones can't open a local HTML file together with its folders.

---

## Editing

All code is in `openldes.html`. The CSS, HTML and script are split into labelled sections with a table of contents at the top, so you can find each part with Ctrl+F.

### Texts (both languages)

Every visible text exists twice, once per language:

```html
<h2><t-en>Why OpenLDES?</t-en><t-nl>Waarom OpenLDES?</t-nl></h2>
```

- Edit the English between the two `<t-en>`.
- Edit the Dutch between the two `<t-nl>`.
- When you add a new text, always add both.

### Logos

Replace a file in `images/` with a new `.png` of the same name.

### Videos

Banner videos should be **MP4 (H.264) in the standard 4:2:0 colour format**. That's the format every browser can play, including Firefox and Safari. Keep them 1080p and short, and ideally make them loop smoothly.

### Colours

The colours are set at the top of the CSS (section 1), for example `--accent` for the teal.

---

## Contact form

The form is ready, but it is **not connected yet**. Until then, it shows a message that nothing was sent.

In the future, it will send each question to the **Sirus Service Desk (Jira)**.

---

## Putting the site online

1. Rename `openldes.html` to `index.html`.
2. Upload `index.html` together with the `images` and `videos` folders.
3. It can be hosted on any static web hosting, such as GitHub Pages or an organisation's own web server.

---

## Browser support

Built for current versions of Chrome, Edge, Firefox and Safari, on desktop, tablets and phones.

---

Website made by **Sirus** · © OpenLDES
