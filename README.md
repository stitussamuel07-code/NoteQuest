# NoteQuest

Turn any notes into a study game. Paste text, get flashcards, and review them with spaced repetition.

## Features
- **Offline card generation**: scores sentences by keyword frequency and blanks out the most informative term (cloze deletion). No server, no API.
- **Optional Claude mode**: add your own Anthropic API key to get higher-quality Q&A cards. The key stays in your browser and is never stored.
- **Spaced repetition**: Leitner boxes (1 / 3 / 7 / 14 day intervals) decide when a card returns.
- **Gamified**: XP, daily streak, mastery bar.
- **Persistent**: progress is saved in `localStorage`.

## Run
Open `index.html` in any browser. No build step and no dependencies.

## Tech
Vanilla HTML, CSS and JavaScript in a single file. Claude API (`claude-sonnet-5-5`) is called directly from the browser, and only when you opt in.

Built for Hackday Dec by Team TrishulX.
