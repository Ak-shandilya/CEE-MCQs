# CEE MCQs
Static site (HTML + vanilla JS) with Firebase Auth + Firestore.

Files: index.html, data.js (offline fallback), firestore.rules.

## Setup
1. Firebase Console > Build > Firestore Database > Rules: paste firestore.rules, then Publish.
2. Build > Authentication > Sign-in method: enable Google and Email/Password. Create the admin user (UID must match the one in the rules/index.html).
3. Authentication > Settings > Authorized domains: add your GitHub Pages domain (and localhost).
4. Serve over http(s) (GitHub Pages or `python -m http.server`).

## Admin HTML question format
<div class="mcq" data-answer="B">
  <p class="q">Question text</p>
  <ul class="options">
    <li data-key="A">Option A</li><li data-key="B">Option B</li>
    <li data-key="C">Option C</li><li data-key="D">Option D</li>
  </ul>
  <div class="explanation">Why B is correct.</div>
</div>
JSON also accepted: [{"q":"...","options":["..",".."],"answer":"B","explanation":".."}]
