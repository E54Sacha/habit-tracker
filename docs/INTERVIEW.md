# Interview practice: habit-tracker (Steady)

10 questions an interviewer could ask about this project, from easier to harder (intern / junior level). Answer out loud first, then open the answer to check. Written 2026-11-30.

**How to use it:** read the question, answer in 30 to 60 seconds as if someone were listening, then click "Answer". If you missed it, reread the file named in the answer.

---

## 1. Logging in (how it works)

Walk me through what happens when someone logs in, from the form to being "logged in" on the next page.

<details><summary>Answer</summary>

The form posts the email and password as JSON to `/api/auth/login` on the Next.js site, which forwards it to FastAPI. The API looks up the user by email (lowercased) and checks the password against its Argon2 hash. If it's right, it creates a JWT signed with a secret, containing the user id and an expiry 7 days later, and sends it back in a cookie that is `httpOnly`, `Secure` and `SameSite=Lax`. The browser then sends that cookie with every request, and the API reads it to know who's asking (`current_user`). A wrong email and a wrong password get the same answer.

Files: `api/app/routers/auth.py`, `api/app/security.py`, `api/app/deps.py`.
</details>

## 2. Streaks (how it works)

How is a habit's streak calculated, and why doesn't it drop to 0 at midnight?

<details><summary>Answer</summary>

The API loads the days a habit was ticked and counts backwards from today: today, yesterday, the day before… as long as each day is in the list. If today isn't ticked yet, it starts counting from yesterday instead, so the streak only breaks once a whole day has been missed, not as soon as the clock passes midnight. "Today" is the user's local date, sent by the browser, because "done on Tuesday" depends on where you live.

Files: `api/app/streaks.py` (`streak`), tested with fixed dates in `api/tests/test_streaks.py`.
</details>

## 3. From push to production (how it works)

What happens between `git push` and the new version being live?

<details><summary>Answer</summary>

GitHub Actions runs five jobs: the API tests against a real PostgreSQL with a coverage check, the front-end lint and build, a check that the Docker image builds and starts with production settings, a Playwright end-to-end test of the whole app, and the coverage badge. Render is set to deploy only after the commit's checks pass (`autoDeployTrigger: checksPass`): it builds the Docker image, and the container runs the Alembic migrations before starting the API. Vercel rebuilds the Next.js front end on its own.

Files: `.github/workflows/ci.yml`, `render.yaml`, `api/Dockerfile`.
</details>

## 4. The /api rewrite (why this choice)

The front end is on Vercel and the API on Render. Why does the browser call `/api/...` on the Vercel site instead of the Render URL directly?

<details><summary>Answer</summary>

So the browser only ever talks to one site. The login cookie is then a first-party cookie, on the Vercel domain: browsers increasingly block cookies from another site (third-party cookies), which would have logged people out. It also means no CORS to configure. Next.js forwards every `/api/*` request to Render with a rewrite set in `next.config.ts`. The catch: the rewrite is fixed at build time, so `API_URL` must be set on Vercel before building.

Files: `web/next.config.ts`.
</details>

## 5. A cookie, not localStorage (why this choice)

Why keep the JWT in an `httpOnly` cookie instead of `localStorage`?

<details><summary>Answer</summary>

JavaScript can't read an `httpOnly` cookie, so if an attacker managed to inject a script into the page (XSS), they couldn't steal the token; anything in `localStorage` can be read by any script. `Secure` keeps it on HTTPS only, and `SameSite=Lax` stops other sites from sending it with their POST requests (CSRF). The trade-off: a single 7-day token can't be cancelled before it expires; logging out only deletes the cookie from that browser.

Files: `api/app/routers/auth.py` (`_set_session`).
</details>

## 6. Alembic migrations (why this choice)

Why change the database only through Alembic migrations, and not let SQLAlchemy create the tables?

<details><summary>Answer</summary>

`create_all` only creates missing tables; it never changes a table that already holds data. A migration is a numbered file with an `upgrade` and a `downgrade`, so every environment (my PC, CI, Neon in production) changes in the same order, and the database records which version it's at. The tests rebuild the schema with the real migrations, and one test fails if a model changed without a migration. Adding `is_guest` to users was migration 0002, with a default so existing rows got a value.

Files: `api/migrations/versions/`, `api/tests/test_migrations.py`.
</details>

## 7. Another user's habit (what would break if…)

What happens if a logged-in user calls `DELETE /habits/5`, but habit 5 belongs to someone else?

<details><summary>Answer</summary>

They get `404 Habit not found`, and nothing is deleted. Every query filters on the logged-in user's id (`_own_habit`), so another user's habit simply doesn't exist for them. It answers 404 and not 403 on purpose: 403 would confirm that habit 5 exists. A test logs in two users and checks that the second can't see, rename, tick or delete the first one's habits.

Files: `api/app/routers/habits.py` (`_own_habit`), `api/tests/test_habits.py`.
</details>

## 8. The sleeping server (what would break if…)

Render's free plan puts the API to sleep after 15 minutes. What happens when a recruiter clicks "Try as guest" after an hour?

<details><summary>Answer</summary>

The first request has to wait while Render starts the container again, about a minute. To soften it, the home page calls `/api/health` as soon as it opens, so the server wakes up while the visitor reads. If an action still takes more than 3 seconds, the page shows "Waking up the server…". If the Vercel proxy gives up (502/503/504), the app wakes the server and retries once, but only for requests that are safe to repeat (GET, PUT, DELETE), never a POST that could create something twice.

Files: `web/src/lib/api.ts` (`wakeServer`, `SAFE_TO_RETRY`), `web/src/components/GuestButton.tsx`.
</details>

## 9. Abuse of "Try as guest" (how to improve)

Each click on "Try as guest" creates an account with demo data. How do you stop it from filling the free database, and what would you improve?

<details><summary>Answer</summary>

Guest accounts are deleted 24 hours after they're created: each new guest creation first removes the expired ones, and their habits and check-ins go with them (`ON DELETE CASCADE`). At most 200 guests can be created per hour, after which the API answers 429. To improve: a rate limit per IP address (like the portfolio's contact form), a scheduled clean-up instead of cleaning only when someone creates a guest, and a limit on how many habits a guest can add (today it's the normal 50).

Files: `api/app/guest.py`, `api/app/routers/auth.py` (`guest`).
</details>

## 10. Revocable sessions (how to improve)

Logging out only deletes the cookie; a copied token works for 7 days. How would you fix that?

<details><summary>Answer</summary>

Two options. A session table: the cookie holds a random session id, the API looks it up on each request, and logging out deletes the row, so the session ends everywhere at once (one database read per request). Or short tokens: a 15-minute access token plus a long refresh token stored in the database, which logout deletes; the access token stays stateless but lives only 15 minutes. For an app this size I'd pick the session table: it's simpler and easy to test. I'd also add a rate limit on login against password guessing.

Files: `api/app/security.py`, `api/app/deps.py`; the README's "What I'd do differently".
</details>
