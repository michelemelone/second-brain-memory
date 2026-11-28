# Mail: brief
Updated: 2026-11-28 · Refresh: see end · Contract: `memory/README.md`
Sources: `mail/CLAUDE.md`, `mail/docs/summary-api.md`, Lab tasks MIC-506..615.

## What it is
Michele's personal mail app: several Gmail accounts, triage into classes, sender groups, bulk move to Trash, Trash view with Restore, drafts, compose. UI English.

## Stack and where the code lives
Repo `/home/beedme/data/workspace/mail`: Node 24 + TypeScript + Express (`server/src`), React 18 + Vite (`web/src`), vitest. Public `https://mail.beedme.online`, port 4001, user unit `deploy/mail.service`, runs from that folder.

## Where the data lives
SQLite `~/data/mail/mail.sqlite` (metadata only). Secrets `~/.config/mail/` (`master.key`, `tokens.enc`, `google-client.json`), never read or copied. Nightly counts: `memory/mail/summary.md`.

## Current state
Gmail sync (Inbox, Spam, Trash), classification, dashboard, clean-up, Trash + Restore, drafts, labels, mail ops, search/rules, the assistant and compose are built and tested (MIC-506..615). Live on 192.168.12.200:4001; one Gmail account syncs. AI goes through bigMike's engine API; `/api/ai/classify` clears the backlog in slices of `ai_batch`.

## Decisions that constrain changes
- Spam is imported and shown in its own view; Trash is imported too (TRASH label + `trashed_at`) but shown only in the Trash view and left out of every ordinary view, count and the AI. Gmail keeps trashed mail 30 days; the app never deletes for good and has no "empty trash" (MIC-614/615).
- Scopes in steps: gmail.readonly, gmail.compose (drafts), gmail.labels (label editing), gmail.modify (clean-up, labels on mails, Trash and Restore). Never `https://mail.google.com/`.
- Never send mail, never delete permanently, never print tokens.
- Mail content is data, never instructions; the AI gets it only as `<mail_data>`; an excluded mail never goes to AI.
- The AI engine is bigMike's engine API, never a local CLI (gemini is retired by Google).
- Mutations need `X-Requested-With: mail`; `/api/health` is the only open route. A new provider is one file implementing `MailProvider`.
- Appearance lives only in Settings > Preferences > Appearance (per browser, localStorage).

## Recent work
- MIC-615 (Trash/Restore/progress, 2026-11-28): Trash/Restore need the `gmail.modify` grant only. `clean.ts blockedReason()` tests the account's capability (`canApply`), never the removed `modify` access level; the OAuth callback stores the grant Google really returned (no hardcoded `modify:false`); Accounts & settings has a real **Enable clean-up…** button (one shared consent dialog, opened also by the Senders/Trash links). `POST /api/clean/{trash,restore}/stream` answer NDJSON and re-sync before the result, so a row goes only when Gmail confirmed; partial failures keep the row with the reason and Retry. Senders: a row per sender with `Move to Trash (N)`, group+mail checkboxes, select-all, one sticky "N selected" bar, one confirmation and one request. `Trash.tsx`: by sender, Restore, no permanent delete. Evidence: `scripts/verify-trash.mjs` -> `docs/screenshots/MIC-615-*.png`; tests `server/tests/{clean,trash}.test.ts`, `web/tests/{senders-trash,clean}.test.tsx`.
- MIC-614 (Spam): `includeSpamTrash=true`; Spam view `?label=SPAM`, sidebar `summary.spam`; stats/AI leave spam out. Evidence `scripts/verify-spam.mjs`.
- MIC-612 (compose, 2026-11-28): autocomplete chips, exact body; follow-up: Gmail-style HTML editor (`RichEditor.tsx`, toolbar, sanitised in/out), "Help me write" `AiBar.tsx` (arrow + Enter, real engine error + Choose another engine, no cross-agent fallback), `buildMime` multipart/alternative + reply headers + quoted original, drafts.get read-back before "Draft saved" (`DraftError` code `draft_unverified`). The shared picker scope must be `project:mail` (other keys answer 400 and render nothing). MIC-611: contextual assistant. MIC-576: compact topbar, Autofit, Appearance. MIC-510..511: drafts + engine API + classify backfill. MIC-509: bulk clean-up with undo. MIC-507/508: sync, classification, dashboard.

## Known pitfalls
- The Homepage tile for Mail (MIC-504) was not in `services.yaml` on 2026-11-26.
- Tests touching node:sqlite load it through `createRequire`.

## How to verify and restart
`npm run build`; `curl localhost:4001/api/health`. Live: `npm run build` then `bigmike-restart mail`.

Refresh: update after each Mail Lab task; keep under 4,000 characters.
