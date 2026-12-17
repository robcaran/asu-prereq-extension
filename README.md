# ASU Prereq Helper

See prerequisites and credit rules next to each course on ASU Class Search, without opening every dropdown.

**[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/ijllgecncbchpbkomjamlglgjciecoia)**

![Class Search results with a prerequisite card next to CSE 205, CSE 220, and CSE 230](images/i1.png)

## What it shows

Each course in your search results gets a small card:

- **Prereq:** courses you need before you enroll
- **Credit for:** courses that ASU lists under the same credit rule, so you can spot overlap

The information comes from ASU's own course API.

![How to read the card: Prereq lists what to take first, and Credit for lists courses that overlap](images/i2.png)

## How to use it

1. Install the extension.
2. Open [ASU Class Search](https://catalog.apps.asu.edu/catalog/classes).
3. Search for a class. The cards appear under each result.

**No cards?** Refresh the page first. If that does not help, right-click the extension icon, choose **Options**, and enter the four-digit term code. You can find it after `term=` in the Class Search URL.

If you set a term code, clear it when the semester changes. It always overrides the term on the page.

## Known limits

The card is a summary. Check the full course details on ASU before you enroll.

- It only shows prerequisites that name a course. Requirements such as credit hours, major, or class standing are left out, and the card may say "None" when one of these exists.
- Some shortened course lists can lose a course. For example, "CSE 110 OR 205" currently shows only CSE 110.
- It hides "C or better" to keep the card short.

## How it works

1. `content.js` finds the courses on the page and works out the term.
2. It asks `background.js` for each course, and `background.js` requests the text from ASU.
3. `content.js` shortens the text and adds the card.
4. It watches the page, so new results get cards too.

| File | Job |
| --- | --- |
| `manifest.json` | Tells Chrome what runs where, and with which permissions |
| `content.js` | Finds courses, shortens the text, and draws the cards |
| `background.js` | Requests course data from ASU |
| `options.html`, `options.js` | The settings page for the term code |

It is plain JavaScript, with no frameworks and no build step.

## Run it locally

1. Clone this repo.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the repo folder.
4. After a code change, click the reload icon on the extension, then refresh Class Search.

To package a release, see [docs/publishing.md](docs/publishing.md).

## Privacy

No accounts, no tracking, and no ads. The extension saves only your term code. Read the [privacy policy](https://robcaran.github.io/asu-prereq-extension/privacy.html).

## Feedback

Found a wrong or missing prerequisite? [Open an issue](https://github.com/robcaran/asu-prereq-extension/issues) with the course code and the term.

## License

[MIT](LICENSE). This is an independent student project. It is not affiliated with or endorsed by Arizona State University.
