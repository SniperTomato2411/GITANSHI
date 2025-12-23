# GITANSHI – Grade 6 Quiz (No JavaScript)

A fun, aesthetic quiz for Chapters 1, 2, 3, 4, 5, 6, and 10 – built using only HTML and CSS (no JavaScript). Plays cheerful sound on correct answers and a sad sound on wrong answers.

## Files
- `GITANSHI/index.html` – main page
- `GITANSHI/styles.css` – styles for layout and look

## How it works (no JS!)
- Tabs (chapters) are controlled by hidden radio buttons.
- Each question uses radio buttons as options.
- CSS selectors like `#q1a2:checked ~ .result.correct` show the correct feedback block.
- `<audio autoplay>` tags inside feedback blocks play a sound when visible.

## How to run
- Just open `index.html` in your browser.
- Internet is required for the sound files (they are loaded from Mixkit). To use offline, download the MP3s and update the `src` URLs.

## Edit questions
- Each chapter panel (`#panelX`) contains one question.
- Change the labels/text for options.
- Update which option is correct by changing the CSS rules at the bottom of `index.html` that control which `.result` shows for each question.

## Credits
- Sound effects from Mixkit (free SFX).
