NursiHub 2.0 — Nursing Learning & Exam Preparation PWA
======================================================

WHAT IS INCLUDED
- Offline-capable Progressive Web App (PWA)
- Nursing admission, licensing, job, academic and practical learning sections
- Existing question bank: 637 questions; 6 model tests (100 questions each) + 37 extra questions
- MCQ and multiple-correct-answer (BCQ) practice
- Results, mistake notebook, custom questions, study timer, progress and badges
- Local data backup (JSON) and restore
- Improved service worker update behavior
- Supabase database starter schema: supabase-schema.sql

RUN LOCALLY
1. Extract this folder.
2. Open index.html in a modern browser for basic use.
3. For PWA install/offline support, publish over HTTPS (or run a local development server).
   Service workers do not run from ordinary file:// URLs.

PUBLISH FREE
1. Upload the contents of this folder to a new Cloudflare Pages or Netlify site.
2. Publish the site using HTTPS.
3. Open the published URL in Chrome on Android and choose Install app / Add to Home screen.
4. After a new release, the service worker checks the network version and keeps an offline copy.

LOCAL DATA AND BACKUP
- Current version keeps profile, results, reading time, mistakes and custom questions in this browser's local storage.
- It is NOT a multi-device account system. Clearing browser/site data can remove local progress.
- Profile > Data Backup downloads a JSON backup. Profile > Restore Backup restores it on the same or another device.
- Restore replaces current local data. Export a backup first.

SUPABASE BACKEND (STARTER ONLY — NOT CONNECTED YET)
1. Create a Supabase project.
2. Open SQL Editor and run supabase-schema.sql.
3. Enable an authentication method (email OTP or password) in Supabase Auth.
4. Create your owner account, then use the SQL instruction at the bottom of the schema to promote that account to admin.
5. Keep the Supabase URL and anon/public key for the next integration step. NEVER put the service_role key in browser code or share it publicly.
6. The current app does not yet call Supabase. The SQL file prepares profiles, question_bank, quiz_attempts and row-level security; a separate integration and end-to-end test are still required.

IMPORTANT CONTENT QUALITY NOTE
- Question bank has not been clinically or academically validated end-to-end.
- 12 questions are explicitly flagged unverified in the source data.
- 537 questions have no explanation text.
- 70 question stems are repeated somewhere in the full bank; some may be intentional repeats, so do not delete automatically.
- Have a qualified nursing educator review every answer, explanation, drug/dose, guideline and exam key before using this app for formal teaching or licensing preparation.

VERSION
2.0.0
