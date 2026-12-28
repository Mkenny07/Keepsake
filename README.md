# SOUL — Audio-only listening prototype

SOUL is a Reels-inspired audio-only listening space about human life: loneliness, relationships, family, pressure, purpose, identity, grief, growth, hope and everyday experiences. It deliberately contains no photo or video posts.

## Current release: private local preview

This is a hand-coded static front-end prototype. It includes:
- responsive liquid-glass listening feed with topic filtering;
- three clearly labelled fictional scripts, spoken by browser speech synthesis;
- captions that highlight words as the demo voice speaks;
- browser microphone recording and audio file selection;
- editable transcript, topic selection and private local drafts;
- local-only comments, care reactions, bookmarks and report-flow examples;
- care guidelines and crisis-support signposting.

## Important limits

**This is not yet a public multi-user community.** It does not have working user accounts, shared cloud audio, server-side moderation, moderator access, speech-to-text alignment, or cross-device syncing. Personal recordings and interactions stay in the current browser profile using IndexedDB/local storage. Reports do not go to moderators. Do not use this preview to collect public submissions or sensitive recordings.

Browser speech recognition for a draft transcript is an optional browser capability and may not be available in all browsers. The included demo recordings are synthetic browser speech reading fictional text, not real user testimony.

## Run locally

Open `index.html` in a recent browser. Microphone access requires HTTPS or localhost and explicit permission.

## Production work still required

Before opening public submissions: connect verified authentication, private audio storage, database-backed profiles/posts/comments, server-side file signature and duration checks, short-lived playback URLs for approved posts, human moderation and appeals, server-side rate limits/abuse controls, block/delete/export workflows, retention policy, privacy contact, age-gate process and tested Row Level Security. Never expose a storage service key to browser code. SOUL is peer listening, not therapy or emergency care.

For urgent help, users should contact local emergency services. Country-specific helplines can be found at https://findahelpline.com/.
