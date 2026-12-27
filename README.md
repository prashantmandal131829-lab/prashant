# NEXORA ACADEMY 3.0 — Cloud-connected starter

This build preserves the previous NEXORA ACADEMY courses, lesson notes, quizzes, browser-local progress, dashboard, pricing information and visual assets. It adds a Supabase connection panel, email/password registration and sign-in, sign-out, and cloud synchronization for course lesson completion.

## 1. Preview locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. The course library and local progress features work without an account.

## 2. Connect a Supabase project
A Supabase project must be created separately. Have a parent/guardian supervise ownership and provider terms.
1. Create a Supabase project.
2. Open **SQL Editor** and run `backend/supabase-schema.sql`.
3. In **Authentication → Providers**, enable Email. Keep email confirmation enabled.
4. In **Authentication → URL Configuration**, add your deployed website URL to Site URL / Redirect URLs.
5. Open **Project Settings → API** (or API Keys). Copy the Project URL and the public anon/publishable key.
6. In the website's Student Access section, paste those two public values and choose **Connect database**.
7. Register with an email you control, confirm the verification email if requested, then sign in.

The public anon/publishable key is designed for browser use when Row Level Security is correctly enabled. Never paste a service-role key, database password, payment secret, or private key into the website.

## 3. What is now implemented
- Existing 10 course tracks, three lessons per track, notes and quizzes are retained.
- Existing local dashboard and progress report remain available.
- Supabase email/password registration, sign-in and sign-out.
- Automatic learner profile and default `student` role on registration.
- Cloud sync for completed lesson indices in `course_progress`.
- Row Level Security policies restrict course progress to its owner.
- Admin-only course and lesson database policies are included as a foundation.

## 4. Still requires separate work before public commercial launch
- The admin page is still a preview; a full admin interface, audit log and tested role provisioning are not implemented.
- Admin role must be granted manually by the trusted project owner in Supabase SQL Editor after verifying the correct account. Do not grant it to an unverified account.
- Course progress is synced; course enrolments, memberships and certificates are not yet fully wired into the interface.
- Real payments are NOT connected. eSewa/Khalti require an approved merchant account and server-side callback/signature verification.
- Certificates are not accredited credentials. Define completion criteria and authorized issuance first.
- Add privacy, terms, refund/cancellation and support policies before collecting learner data or accepting payment.
- Test email confirmation, password reset, RLS and backups before inviting other learners.

## 5. GitHub Pages note
GitHub Pages can host this frontend. Supabase provides the separate authentication/database service. The browser stores the public project URL and public key in local storage. No private secrets should be committed to GitHub.

For a minor project owner, a parent/guardian should supervise cloud provider accounts, data handling, merchant onboarding and legal/business obligations.


## Visual upgrade (3.0)
- Added ten original HD portrait book-style course covers (900 × 1200), one for every free and paid course.
- Each cover includes the NEXORA ACADEMY imprint, course title, category, subtitle and a consistent premium frame.
- Course cards now use a portrait 3:4 book-cover layout instead of a short, stretched banner; the course details view displays a larger portrait cover.
- Added a softly animated hero image and animated decorative light ring; reduced-motion settings are respected.
- Course photographs are bundled locally in `assets/`, so they do not depend on external image hosts.
