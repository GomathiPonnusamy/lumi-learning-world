# Lumi — Learn · Explore · Grow

A small, friendly learning space for early learners, built as a simple browser-based website.

**Version:** 1.0   
**Status:** Early prototype / Version 1  
**Primary file:** `index.html`

Lumi is designed around the idea that little steps can lead to big discoveries. The interface uses a soft lavender theme, playful learning illustrations, and simple subject areas for English, Maths, and Tamil.

## Preview

Open `index.html` in a modern browser. No build step, package manager, account, or server is required for the current version.

## Version 1 features

### Learning areas
- **English:** alphabet cards, digraphs, reading words, colours, fruits, vegetables, transport, animals, birds, insects, occupations, opposites, animal homes, and days of the week.
- **Maths:** number-learning screens and short practice activities, including basic addition, subtraction, and number order.
- **Tamil:** learning cards for Uyir, Mei, Uyirmei, and Aaytha letters, with a “Learning now” filter.

### Learning interactions
- One learning card displayed at a time.
- Previous and next navigation, card counter, and progress dots.
- Touch swipe navigation and keyboard arrow-key navigation.
- Browser text-to-speech where a suitable voice is available.
- A five-question quiz flow with shuffled choices, encouraging feedback, score stars, and a try-again action.

### Worksheet generator
- Choose English or Maths.
- Select one or more lessons, or select all / clear the selection.
- Choose the question count (5–30).
- Choose an English worksheet style: mixed, picture choices, matching, or first-letter practice.
- Generate or regenerate a worksheet.
- Print or use the browser's **Save as PDF** option. The student copy is followed by a teacher copy and answer key.
- The most recently generated worksheet is stored in the current browser's local storage.

### Parent tools
- Add a simple custom lesson with cards.
- Choose a subject and a basic lesson type.
- Delete custom lessons.
- Export and import custom lessons as JSON.
- Custom lessons are saved in the browser's local storage on the current device.

### Design
- Lumi name and tagline: **Learn · Explore · Grow**.
- Lavender and violet visual theme.
- English, Maths, and Tamil subject areas use distinct accent colours.
- Growth and Lift-off illustrations support the “Little Steps, Big Discoveries” message.
- Responsive layout intended for phone, tablet, and desktop screens.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Browser `localStorage` for custom lessons and the latest worksheet
- Browser Speech Synthesis API for spoken prompts (voice availability depends on the device and browser)

There are no external JavaScript libraries or build tools required by the current website.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a current browser such as Chrome, Edge, Firefox, or Safari.
3. Use the Home screen to enter a subject or open the worksheet and parent tools.

For the current version, the website is a client-side HTML file. Some browser capabilities, especially speech voices and local storage, vary by browser and device.

## Data and privacy notes

- Custom lessons and the latest worksheet are stored in the browser's local storage.
- This data is local to the browser profile and device; it is not automatically synced between devices.
- Use the JSON export feature to back up custom lessons before clearing browser data or moving to another device.
- The current version does not have user accounts or a cloud database.

## Repository structure

```text
lumi-v1-github/
├── index.html                 # Complete Version 1 website (HTML, CSS, JavaScript)
├── README.md                  # Project introduction and usage guide
├── PROJECT.md                 # Version 1 scope, design and development notes
└── assets/
    ├── lumi-app-icon.png      # Standalone Lumi app / brand icon
    └── growth-and-liftoff.png # Growth and Lift-off illustration artwork
```

The current `index.html` embeds the images it needs as data URLs, so the website can still display its branding if the standalone files in `assets/` are not loaded separately. The asset files are included for future reuse and maintenance.

## Current limitations (known Version 1 scope)

This is an initial commit, not a finished learning platform. Some planned features are not implemented yet:
- The story area is a **Coming soon** placeholder.
- Lesson content uses simple built-in visual representations, including emoji; it is not yet a full illustrated image library.
- The quiz is currently a multiple-choice flow. A fully interactive drag/tap matching-lines activity is not yet included.
- Worksheet generation is a starter implementation; the selected worksheet style does not yet provide every distinct question layout.
- Parent lesson editing, reordering, image uploads, and richer audio fields are not yet included.
- Handwriting / cursive tracing activities are not yet implemented as a complete practice system.
- Offline-first PWA installation and service-worker caching are not yet configured.
- No cloud sync, accounts, analytics, advertising, or backend service is included.

## Development approach

Keep Version 1 stable as the initial baseline. Add improvements in small, testable commits. Update this README and `PROJECT.md` whenever a feature is added, changed, or deferred.

## Initial commit suggestion

```bash
git add .
git commit -m "Initial commit: add Lumi learning website v1"
git push -u origin main
```

## License

No open-source license has been selected yet. Unless a license is added, the repository is publicly viewable if made public, but others do not automatically receive permission to reuse, modify, or distribute the code. Choose a license deliberately before inviting reuse.
