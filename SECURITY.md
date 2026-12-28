# SOUL preview security boundary

This repository currently ships only a static, browser-local prototype. There is no API that accepts community posts, no account system, no public audio bucket, and no moderator workflow. Local recordings are stored in IndexedDB under the site's origin; browser storage can be deleted by clearing site data.

Before public sharing, implement and independently test:
- verified authentication and server-side authorization;
- a private audio bucket with owner-scoped upload/read policies;
- server-side file-signature, MIME, size and duration validation;
- public playback only for approved posts, with short-lived signed URLs;
- human review of public audio and replies before publication;
- server-side rate limiting, bot protection and abuse reporting;
- staff roles that cannot be self-assigned;
- blocking, account deletion, data export and a clear retention schedule;
- a real moderation team and published privacy contact.

Do not put a service-role key, storage secret or privileged key in browser code. Do not claim perfect anonymity: voices and spoken details can identify a speaker. SOUL is peer listening, not therapy or emergency care. If someone may be in immediate danger, encourage local emergency services; country-specific crisis support is listed at https://findahelpline.com/.
