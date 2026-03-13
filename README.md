Nimiza README
Nimiza is a fully self-contained, interactive single-page web application designed as an educational platform for children aged 3-8. It features colorful characters (Nino, Miko, Zara) that teach life skills like curiosity, kindness, confidence, and problem-solving through stories, games, modals, and engaging animations.
​

Features
Hero Landing Page: Animated characters with hover speech bubbles and voice synthesis using Web Speech API.

Interactive Modals: Storybook reader (6 stories with read-aloud), balloon pop game, slide puzzle (3 levels), characters showcase, animated reels placeholder, daily routine tracker, and mood ring dashboard.

Sections: Characters grid, products (stories/games), skills development, parent benefits, testimonials, contact form.

Advanced Components: Custom cursor, walking characters, scroll reveals, glassmorphism cards, mood tracking with AI-like summaries, habit streaks, journal, calendar view.

Games & Activities: Balloon pop (score-based), slide puzzle with solvable shuffles, story reader with TTS.

Responsive Design: Mobile-first CSS with media queries for tablets/phones.
​

Quick Start
Save the file as NIMIZA.html.

Open in any modern browser (Chrome/Firefox/Safari recommended for voice features).

No server or dependencies needed—pure HTML/CSS/JS with Google Fonts CDN.

Interact via clicks: Hover characters for greetings, click products for modals/games.
​

Tech Stack
HTML5/CSS3: Custom animations (keyframes), CSS variables, grid/flexbox, backdrop filters.

Vanilla JavaScript: Event handling, modals, games logic (puzzle shuffling/solving), localStorage simulation via JS objects, Web Speech API for voices.

Fonts: Nunito (body), Fredoka One (headings) via Google Fonts.

No External Libs: Self-contained (230k chars).
​

Customization
Edit stories in STORIES array (JS section).

Modify habits/journal data in drHabits, drCompletions, drJournal.

Tweak colors via CSS --var roots (yellow, blue, purple themes).

Add videos to reels modal by replacing REEL1.mp4 sources.

Extend mood ring data in MRDATA for personalized tracking.
​

Known Limits
Voice synthesis browser-dependent (English voices best).

Demo data hardcoded; persist via localStorage for production.

Puzzle ensures solvable states via even permutations.
​


