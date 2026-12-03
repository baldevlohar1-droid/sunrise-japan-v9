# SUNRISE JAPAN V8 — Local Recruitment Prototype

## Requirements
Node.js 20+; Chrome or Edge; Windows PowerShell.

## Run
1. Extract ZIP.
2. Open PowerShell in the folder containing `server.cjs` and `package.json`.
3. Optionally create a recruiter account BEFORE the first launch:

```powershell
$env:ADMIN_EMAIL="recruiter@example.com"
$env:ADMIN_PASSWORD="Choose-A-Long-Unique-Password-123!"
node server.cjs
```

Replace the sample email/password with your own private credentials. **Do not send the password to anyone.** On subsequent runs, `node server.cjs` is enough; the account remains in the database.

4. Open `http://localhost:3001` in Chrome.
5. Register a candidate account, log in, request a booking, select it and start the voice practice interview.
6. Log out and log in with your recruiter credentials to review bookings and reports.

## Important
- Do NOT use `npx serve .`: this project requires the Node backend (`node server.cjs`).
- No npm install required. Node built-in modules only.
- Local server binds to 127.0.0.1 (not accessible to phones or other computers). This is intentional for safety.
- `data/database.json` is a JSON-file database with atomic file replacement, suitable for a single-user demo, **not** a production-grade database. It stores candidate information and interview reports unencrypted on disk. Keep the folder private. Do not put it on GitHub.
- Passwords are salted and hashed with scrypt; sessions are held in memory and expire after 8 hours. Server restarts log users out.
- This demo does not provide password reset, rate limiting, account verification, CSRF tokens, full audit logs, backup/recovery, or production session storage. Do not expose it publicly or use real applicant data.
- Dates/times are intended to be entered in Japan local time; this demo does not handle time zone conversions or booking conflicts.
- V8 has a talking CSS avatar, browser speech synthesis and optional speech recognition. It does not include video recording; the separate V7 demo had recording. No generative AI API is used.
- Recruiters should make all hiring decisions themselves; no automated candidate scoring is provided.
- To migrate to production, use a proper database (PostgreSQL), HTTPS, role-based authorization, persistent secure sessions, backups, data retention and deletion controls, consent notices, security review and privacy compliance.
