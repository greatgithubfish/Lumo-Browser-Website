# Lumo website

The bilingual marketing site and user guide for Lumo Browser, published with GitHub Pages:

- Website: https://greatgithubfish.github.io/Lumo-Browser-Website/
- App Store: https://apps.apple.com/app/id6794906429
- Support: https://github.com/greatgithubfish/Lumo-Browser-Support/issues

## Content

`index.html` presents the browser, an interactive tour with real iPad and iPhone screenshots, three switchable website palettes, feature illustrations, a 7.3 floating player preview, a bilingual 7.2 Page Notes demo, the input method and Page Shockwave recordings, and a release archive through 7.2. The sharing image is the iPad screenshot.

`support.html` retains the existing guide anchors. The 7.3 preview covers floating player controls, decoder limitations and the Duo sidebar. The 7.2 guide covers excerpts, iCloud Drive, bookmarks, device layouts, zoom, keyboard input and start page backgrounds. Search, language switching and appearance are shared through `assets/site.js` and `assets/website.css`.

The illustrative controls do not connect to accounts or read passwords. The recording plays on request and pauses when the document is hidden. No frontend build or third-party runtime is needed.

## Preview locally

```sh
python3 -m http.server 8666 --bind 127.0.0.1
```

Open `http://127.0.0.1:8666/`. Use `?lang=zh` or `?lang=en` to choose a language.

## Release status

7.2 is available. 7.3 is labelled as a preview until it goes live. The demo uses sample text and never saves user data.

## Deployment and verification

GitHub Pages publishes the root of `main`. Push the reviewed website commit, then verify the Pages build and the live HTML/CSS/JS.

The redesign was checked at widths 320, 390, 768, 1024 and 1440 in both languages, with light/dark appearance, reduced motion, working demo controls, guide search, empty-search results, disclosure controls, and local asset/anchor checks.
