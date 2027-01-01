# Lumi — Project Notes (Version 1)

## 1. Project identity

- **Project name:** Lumi
- **Tagline:** Learn · Explore · Grow
- **Version:** 1.0 — initial commit
- **Project type:** Browser-based early-learning website
- **Primary audience:** Young children practising foundational English, Maths, and Tamil
- **Supporting user:** Parent / caregiver managing simple custom lessons and worksheets

The core idea is that small learning steps can lead to big discoveries. The visual language is soft, friendly, and encouraging rather than competitive.

## 2. Version 1 objectives

1. Provide a simple home screen for English, Maths, and Tamil.
2. Present foundational learning content as individual cards.
3. Offer short, low-pressure multiple-choice quizzes.
4. Provide a basic worksheet generator for English and Maths.
5. Let a parent add and manage a small set of custom lessons locally.
6. Establish Lumi's visual identity and a maintainable GitHub starting point.

## 3. Screen map

| Screen / area | Version 1 purpose |
|---|---|
| Home | Entry point to English, Maths, Tamil, worksheet generator, parent tools, and Stories placeholder |
| Subject | Lists the lessons for the selected subject |
| Lesson | Displays one learning card at a time with navigation and speech button |
| Quiz | Runs a five-question multiple-choice round and displays the result |
| Worksheet generator | Selects lessons and creates printable student and teacher copies |
| Parent tools | Adds basic custom lessons, deletes them, and imports / exports lesson JSON |
| Stories | Placeholder marked as coming soon |

## 4. Content areas

### English
- Lowercase letters a–z
- Capital letters A–Z
- Digraphs
- Reading word list
- Colours, fruits, vegetables, transport
- Domestic and wild animals
- Birds and insects
- Occupations
- Opposites
- Animal homes / habitats
- Days of the week

### Maths
- Number-learning content
- Basic addition and subtraction practice
- Before, after, and between number practice

### Tamil
- Uyir letters
- Mei letters
- Uyirmei letters (the currently selected introductory set)
- Aaytha letter
- Learning Now filter for selected letters

## 5. Interaction and accessibility direction

- Keep navigation clear and controls easy to tap.
- Use one learning card at a time to reduce visual overload.
- Support touch swipes and keyboard arrow keys for card navigation.
- Use browser speech synthesis when an appropriate voice is available.
- Keep feedback encouraging and avoid punitive language.
- Respect the browser's local storage boundary: custom content is stored on the current device/browser profile.

## 6. Visual system

- **Main background:** pale lavender
- **Primary accent:** violet
- **Cards:** white / near-white with rounded corners
- **English accent:** violet
- **Maths accent:** blue
- **Tamil accent:** teal / mint
- **Feedback:** green for correct, warm amber for retry
- **Illustration direction:** friendly pastel artwork; Growth and Lift-off motifs in the “Little Steps, Big Discoveries” area

## 7. Technical structure

Version 1 is intentionally simple:
- `index.html` contains the page structure, styles, lesson data, and browser-side JavaScript.
- `assets/` stores reusable standalone image assets.
- `localStorage` stores custom lessons and the latest generated worksheet.
- Speech uses the browser's built-in Speech Synthesis API.

There is no server, database, login, build pipeline, or third-party runtime dependency in this version.

## 8. Data handling

- Built-in lesson data is embedded in the website.
- Parent-created lesson data is saved to local storage.
- Parent-created lesson data can be exported and imported as JSON.
- The latest worksheet is saved locally in the browser.
- Clearing browser storage may remove locally saved custom lessons and worksheet data; export a JSON backup first.

## 9. Known gaps / future backlog

These are future enhancements, not promises of the current Version 1 implementation:
- Complete cursive / handwriting tracing activities and handwriting guides.
- Rich picture assets instead of emoji for all vocabulary cards.
- More varied quiz types, including interactive matching.
- Fully differentiated worksheet layouts for each worksheet style.
- Editing and reordering parent-created lessons; optional image upload and richer card fields.
- More robust Tamil pronunciation handling based on installed voices.
- Story library and story activities.
- PWA manifest, install experience, and service-worker offline caching.
- More thorough testing across Android phones, tablets, and desktop browsers.

## 10. Versioning and change log

### v1.0 — Initial commit
- Established Lumi branding and lavender visual direction.
- Added English, Maths, and Tamil subject areas.
- Added lesson-card navigation and browser speech support.
- Added basic five-question quiz flow.
- Added starter worksheet generator and print-to-PDF workflow.
- Added basic parent custom-lesson creation, deletion, JSON export, and import.
- Added responsive layout styling.

Future releases should add a dated entry here and describe only features that have actually been implemented and tested.
