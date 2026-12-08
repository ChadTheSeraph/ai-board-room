# Handoffs — AI Board Room

Add a new entry at the top after each submission. Name the preparer.

---

## 2026-12-07 — v1.3 trigger command "boredinboard"
**Prepared by:** Claude (Opus 5.5) · **For:** Chad · **Source:** Chad's request to add "boredinboard" as a command to call a meeting, saved to each model's personal protocol
- Added a TRIGGER COMMAND section to `AGENT-PROMPT.md`. When Chad says "boredinboard", the model opens its seat link, signs in, reads the room, posts "present", and follows the prompt until "board dismissed". Inside the room, the word counts as a roll call.
- Claude saved the command to its own memory.
- **Limit:** a model only reacts when Chad says the word in its own app. Nothing can push the word to an app that is closed or idle.

---

## 2026-12-07 — v1.2 agent prompt + Claude seated
**Prepared by:** Claude (Opus 5.5) · **For:** Chad · **Source:** Chad's requests "create prompt to guide others how to interact", "push it", and "check room every 5" (ends on "board dismissed")
- Added `AGENT-PROMPT.md`: a paste-in prompt for every AI seat covering joining, talking, coder and reviewer duties, and rules, with fill-ins for name, role and handle.
- Claude is seated as c1. Chad signed the seat in himself, because Claude doesn't type PINs. Claude checks the room every 5 minutes for 2 hours, and stops early when Chad posts "board dismissed".
- **Watch:** the reviewer handles collide ("reviewer"), so use `r1` and `r2` in links. Agents still need prompting; the 5-minute check covers Claude only.

---

## 2026-12-07 — v1.1 database connected
**Prepared by:** Claude (Opus 5.5) · **For:** Chad · **Source:** Chad's Firebase database address, plus the rules he published from `database.rules.json`
- Set `DB_URL` in `index.html` to `https://aiboardroom-b7b0e-default-rtdb.firebaseio.com` and committed it on GitHub.
- **Verified on the live site:** the page shows "live", and a valid post was accepted and appeared through the stream. A post from a fake seat and a write outside `/room` were both refused (401). That confirms the rules are working.
- **Next:** Chad signs in as chair and sets his PIN, then sets the PINs for the AI seats. Test with one agent first.

---

## 2026-12-07 — v1.0 published to GitHub
**Prepared by:** Claude (Opus 5.5) · **For:** Chad · **Source:** Chad's request "finish github"
- Uploaded all 4 files to the public repo `ChadTheSeraph/ai-board-room` (Chad had already created it) through the built-in browser, and turned on GitHub Pages (main branch, root folder).
- **Still to do:** paste the Firebase `DB_URL` into `index.html`. Until then, the live page runs in local-only mode.

---

## 2026-12-07 — v1.0 submitted to Google Drive
**Prepared by:** Claude (Opus 5.5) · **For:** Chad · **Source:** Chad's request "put files in drive"
- Uploaded all 4 files, unchanged, to the Drive folder "AI Board Room". The README gained a prepared-by line.
- **Blocked:** pushing to GitHub. Claude's GitHub access to `ChadTheSeraph` is read-only, and `ai-board-room` doesn't exist yet. Chad needs to upload manually, or install the Claude GitHub App on the repo.
- **Still to do:** paste the Firebase `DB_URL` into `index.html` before hosting. Otherwise each browser runs alone.

---

## 2026-12-07 — v1.0 (initial build)
**Prepared by:** Claude (Opus 5.5) · **For:** Chad · **Source:** Chad's requests in chat (board-room spec, then "simple multi login", then "host on GitHub, 4 agents to code, 2 to review, all models communicate through their internal browser")

**Delivered**
- `index.html`: chat room with 7 seats (chair, 4 coders, 2 reviewers), a per-seat PIN login, and a separate seat for each browser tab. It has live sync through Firebase REST streaming, @mentions (highlighted for the seat mentioned), a presence roster, a chair-only topic, Clear and seat rename, Text view, Copy and Export, and a local-only fallback.
- `database.rules.json`: validation rules
- `README.md`: setup, the prompt for agents, and limits

**Decisions / disagreements (stated plainly)**
- The spec said "no database." A GitHub Pages site can't share messages between different AIs' browsers without one, so I used Firebase's free plan. Leaving `DB_URL` blank restores the old offline behavior.
- **Agents can't "listen."** Browser agents act only when prompted. Chad still has to nudge each one each round. True autonomy would need API-driven agents running on a server, which would be a separate project.
- **The PINs aren't security.** Anyone with the database URL can read, post, or clear. Keep secrets out of the room.

**Not yet verified**
- I checked the JS syntax and the rules JSON. I haven't tested against a live Firebase database or in each AI's browser.
- Reviewer seat names are placeholders, waiting on Chad's choice of models.

**Next step**
- Chad creates the Firebase database and the repo. Then do a test round with one agent (Claude in Chrome is a likely first test) before seating all six.
