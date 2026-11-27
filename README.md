# Deutsch Daily – Fluency 2.0

A self-contained English-to-German learning app for an adult intermediate learner in Switzerland. The vocabulary levels are approximate teaching bands, not an official CEFR list or a guarantee of native-level fluency. Swiss Standard German spelling (ss) is used, and regional terms and informal expressions are labelled where relevant.

## Content and practice
- 3,237 German learning entries (3,235 distinct German forms; two original entries are retained in separate contexts to preserve progress) (including 534 natural expressions, collocations, idioms and sentence patterns), grouped into 41 topics. B1: 1,049; B2: 1,001; C1: 653; Natural: 534.
- 287 entries include German example sentences. Many of the expressions are themselves usable utterances. Not every individual word has an example.
- 20 grammar lessons, 100 questions, including paired connectors, passive alternatives, nominalisation, reported speech, participle modifiers and modal particles.
- Stage selection; English-to-German flashcards and written recall; German-to-English quizzes; listening recognition; noun article quizzes; dictionary search; spaced repetition; retry missed items; optional self-marking for valid alternate translations.
- Daily mixed practice introduces new cards using flashcards and reviews previously seen cards in mixed modes. New words are weighted towards practical verbs, adjectives and common expressions. Due review works across all levels. Daily goals: 5, 10, 15, 20, 30, 40, 50 answers. A correct rating advances a word's interval to 1, 3, 7, 14 or 30 days; a miss makes it due immediately. Three consecutive correct ratings or answers count as app mastery, not real-world proficiency.
- Speech uses device-provided German text-to-speech; audio quality and offline availability depend on the installed voice. Written questions match the target wording and support Swiss/German ss/ß and umlaut transliterations. Other correct translations can be self-marked.
- Data stays locally on the device. No login, analytics, backend or API key is required. Export/import JSON backups are available in Progress.

## Run on your Mac
1. Unzip, open the folder in VS Code.
2. Run `python3 -m http.server 8000` in the VS Code terminal.
3. Open `http://localhost:8000` in your browser. Stop with Ctrl+C.

The standalone Preview HTML is for trying the app immediately. Use the full ZIP for hosting, installation and offline caching.

## Install on iPhone (free web app)
1. Create a public repository at https://github.com/new named `deutsch-daily`, or use your existing repository from version 1.
2. Upload the contents of the ZIP to the repository root (index.html must be at the top level). Commit. For a new repository go to Settings > Pages > Deploy from a branch > main > /(root), then save.
3. Open the published HTTPS URL in Safari on the iPhone. Tap Share > Add to Home Screen, enable Open as Web App if shown and tap Add.
4. Open the installed icon while connected to the internet; visit the app and wait for its service worker to finish caching. Test text practice in Airplane Mode. The preview HTML is not installable by itself.

Apple instructions: https://support.apple.com/guide/iphone/iphea86e5236/ios
GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Upgrade from version 1
Export a backup in the old app's Progress screen before updating. The existing 162 vocabulary IDs and 14 grammar IDs and local storage key are retained. Commit the replacement files to the SAME GitHub Pages repository and path. Reopen online and reload as needed. If progress was previously stored under a different browser origin, import the JSON backup instead. Existing installed app identity (manifest id) is unchanged. The new service worker cache is version 2. Browser storage may be cleared or evicted; the app does not sync across devices.

## Edit the project
- `data.js` is the authoritative live vocabulary and grammar content; IDs must remain stable to retain progress.
- `vocabulary.csv` is a UTF-8 export of all current entries for browsing/editing in other tools; CSV edits do not automatically update data.js.
- `vocab.tsv`, `expanded.tsv`, and `grammar.py` contain the original authoring material. The original grammar.py does not include the six additional lessons; these are in data.js.
- `app.js`, `style.css`, `index.html`: app logic, styling and layout.
- `manifest.webmanifest`, icons, `sw.js`: install identity and cache. Increment the service-worker cache name on subsequent releases. Do not upload progress backups or personal information to the public repository.

## Verification and limitations
JavaScript syntax and mobile-sized Chromium UI flows were checked for all major modes, level selection, search, missed-answer retry, self-marking, grammar quizzes and progress using mocked local storage. Physical iPhone installation, actual device speech output, and service-worker offline behavior on a hosted HTTPS site have not been end-to-end verified. Test these after publishing. All content was authored for this project and has not been professionally proofread. The list is not a complete native-speaker lexicon; conversation, reading, listening and writing outside the app remain essential.
