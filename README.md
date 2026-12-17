# KP ONLINE CLASS LMS – Prototype v1.0

This is a front-end demonstration only.

## Run
1. Extract the ZIP file.
2. Open `index.html` in a modern browser.
3. Demo Admin: `admin` / `KPdemo2026!`
4. Demo Student: `KP1001` / `Student2026!`

## Included in this prototype
- Sinhala + English interface
- Demo admin and student login screens
- Admin dashboard
- Student dashboard
- Demo learning-material listing
- Admin can add sample Tute / Video / Assignment links during the current browser session
- Grade-based visibility in the demo

## Important limitations
This is NOT a production LMS and must not be used for real student accounts or private student information.
- Demo credentials are visible in the source code.
- Login is client-side only and is not secure.
- Data is kept in page memory and is lost when the page is refreshed.
- No real database, Google Drive API, YouTube privacy integration, assignment file uploads, password reset, payment control, or student marks database is connected.

## Production build plan
1. Create Supabase project and production database.
2. Implement secure username/password authentication. The student-facing login can use usernames while the backend securely maps them to Supabase Auth identities or a server-managed identity system.
3. Add roles: admin, teacher, student.
4. Add database tables for profiles, grades, enrollments, lessons, assignments, submissions, grades/marks, and announcements.
5. Enforce Row Level Security so students can only read content for enrolled classes and access their own submissions/results.
6. Connect Google Drive using a server-side integration; do not expose service-account credentials in browser code.
7. Store YouTube video IDs/URLs and apply appropriate privacy controls. Unlisted links are shareable and are not DRM protection.
8. Add secure assignment upload storage, file validation, size limits, and teacher-only marking.
9. Deploy using a hosting plan whose terms allow commercial tutoring use.

Do not put real passwords, API keys, service-account JSON, or student personal data in this prototype.
