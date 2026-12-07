# Mission: test Grit (gym app) as a real new user

Read `AGENT_BRIEF.md` first. Its Tools, Rules and Final report sections apply
unchanged. This file only replaces its "What to check" section.

## The app
Grit is a dark-only gym app with three tabs of purpose plus a shop:
- TRAIN: workout templates (max 7 per user), exercise library, start and log a
  workout, sets, personal records (PRs).
- PROGRESS: analytics (body, recovery, muscles), PRs, streak (counts app opens).
- CONNECT ("My coach"): pick a Captain (coach), care team, gyms (membership, check-in).
- SHOP ("Marketplace"): browse products, reserve, pay at pickup. No online payment.
AI features are off in this build. Do not report missing AI as a bug.
The backend is a live test database. All accounts on it are test accounts.

## Account
Sign up with a NEW account: e-mail `<persona><4 random digits>@example.com` (the app rejects
addresses with two dots after the @, a known bug: do not report it again),
password `GritTest!2026`. If sign-up needs e-mail confirmation and blocks you,
report it as a blocker with screenshots, then explore every screen reachable without login.
Never enter a real name, phone number, card or address. Use "Test <persona>".

## What to check
1. Sign-up, consent screens, onboarding, until the dashboard.
2. Your persona's goal (personas.json, `goal`).
3. TRAIN: create a template, start it, log 2 exercises with sets, finish. Is the log saved?
   Does a PR appear in PROGRESS after a heavier set?
4. PROGRESS: do the numbers match what you just logged? Empty states before any data?
5. CONNECT: open My coach, browse Captains and gyms. Do not send real requests to
   people whose names look real; a request to a profile named "test" is fine.
6. SHOP: open a product, try to reserve. Expect pay-at-pickup, prices in EGP.
7. Layout on THIS device: cut text, keyboard covering buttons, dark contrast, large text.
8. Errors: wrong password, empty fields, going back mid-workout, leaving the app and returning.
