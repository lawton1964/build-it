# Build IT v3.2.1

## Server status (15 Dec 2026)
- Supabase project **Build IT** in Sydney: `https://cdlzsnmkgnjohtmjgryl.supabase.co`
- Database tables, row-level security, two-step login policies and the private photo bucket are set up. Supabase's security check reports no issues.
- Functions live: `share`, `ai-helper`, `delete-account`.
- The app and `r.html` already point at this server. Without an account, the app still makes no network calls.
- Still to do by you: add the `ANTHROPIC_API_KEY` secret, set the Auth settings below, host the files and test on a phone.

Jobs, quotes, stage invoices, extra work, plans, subbies and money for Australian builders and handymen. Single-file offline PWA plus a small share server.

## Files
- `index.html`: the whole app. `manifest.webmanifest`, `sw.js`, `icons/`
- `r.html`: the client and subbie job page. Set `API` at the top to your share function address.
- `supabase/schema.sql`: tables, row-level security, Plus table and private photo bucket
- `supabase/functions/share`, `delete-account`, `ai-helper`, and `_shared/common.ts`
- `privacy.html`, `delete-account.html`, `.well-known/assetlinks.json` (for Google Play)

## Try it now
Open `index.html`, tap **Try it with sample jobs**, and look around. Clear them in Settings. Open `r.html#demo` and `r.html#demo-subbie` to see the client and subbie pages with sample data.

## Fully working (run in a headless browser at 360 and 390 px, light and dark)
- Today: today's job hero with Navigate, Call, Start hours (timer with progress ring), Photo, Stage done, and Next job. A slim orange line for what's waiting on you, which expands in place. Up next rows. Lock-in before 11am and wrap-up after 3pm as one-line prompts. Wins only once there is one.
- Jobs: search, Active/Quoted/Waiting/Done chips with counts, rows with status, money owed and comment count
- Job summary first: who has it, last reply, replies to review with Accept / Not yet / Use new date, where it's up to with ticks and the next step highlighted, money at a glance with a private "only you see this" line, and a latest timeline. Costs, Plan, Invoices, Files and Details sit behind rows. Edits open in short sheets.
- Quotes, stage invoices (GST split correctly), tax invoice or plain invoice, extra work that needs a yes, subbie bills, materials with at cost / markup / not charged, barcode with typed fallback
- Money: owed hero with the oldest overdue and Remind them. Detailed mode adds GST this quarter, money at risk, forecast and workload.
- Feel: swipe right to finish, left to park, with coloured labels and Undo for 5 seconds. Buzz on Android. Sheets rise, ticks pop, screens ease in. All respect reduced motion.
- Comments on jobs, quotes, invoices and steps: your notes on the right, replies on the left. You can record a reply that came by phone or text.
- Sending: WhatsApp, Messenger, Text, Email, Other apps, Copy. It remembers each person's last choice and puts it first.
- Themes Auto (follows the phone), Light, Dark, Sunlight. Simple and Detailed mode. Text size. Inline SVG icons, no emoji.
- **Privacy guard, tested with deliberate leaks:** a private field, private wording and hidden timing were all blocked. The same check runs on the share server.
- Share page `r.html`: open / overdue / replied chips, overdue first, accept quote, approve or decline extra work with a reason, progress, photos, notes as quotes, "Ask for something" with a job picker, up to 4 photos, and a Send back bar (floating on desktop). Subbie version: accept, can't do it, ask for a new date, mark done. Tested in demo mode.
- App side of replies: tested with a simulated server. A reply lands in To review and in the job thread. Accepting it updates the job.

## New in 3.2: AI and automation
Every AI feature works offline first and gets smarter online (Plus, through the `ai-helper` function, which checks Plus and a monthly cap).
- **Quick quote** (Add, or Costs): type or say the job, for example "replace 3 downlights $45 each, 2 hours, 1 new switch $28". It drafts labour, materials and plan steps, and reuses your own past prices. Review and untick, then add to a job or make a new one. Tested offline on varied phrasing, and online with a simulated server.
- **Receipt capture** (Add, or Costs): snap a receipt. Online, AI reads the supplier, ABN, invoice number, date, total, GST and items. Offline, you type the total and GST defaults to one-eleventh. Each item lands on the job as a bought material at cost ex GST, with the photo kept. Tested offline, and online with a simulated server.
- **Automations** (Settings, Automations): chase quotes after 3, 5 or 7 days, invoice reminders on a 1/7/14-day (or other) schedule with friendly, firmer and final wording, and Friday progress updates. They line up in "Ready to send" on Today. You check each one and tap Send. Tested.
- **Progress update** (job, Send): drafted from ticked steps, new photos, extra work waiting and open invoices. Polished by AI online.
- **For accountants:** void an invoice with a reason instead of deleting it (a job with live invoices can't be deleted), aged debtors in Reports, and Xero-style sales and bills CSV exports with account and tax codes (set the codes in Business details). Check the columns against Xero's current import template before relying on them.
- **Server:** `ai-helper` now handles quote_draft, receipt_read and message polishing, with a monthly cap (`AI_MONTHLY_CAP`, default 300) stored in a new `ai_usage` table. Run the new part of `schema.sql`.

## New in 3.1
**Reports** (More, Reports, or from Money): pick dates (this week, this month, last month, this BAS quarter, this or last financial year, or your own dates) and what to include (invoiced, paid, materials, subbie bills, hours, extra work, quotes, jobs). Group by type, job, client, month or who. Totals sit at the top. Tap a group to see its items. A private "left after costs" line and GST difference show when both sales and costs are included. Export CSV or PDF. Tested at 360 and 390 px, light and dark.

**Security** (Settings, Security):
- App lock with a 4 to 8 digit PIN. Locks on open, after you leave the app (straight away, 1, 5 or 15 min) and after idle time. Easy PINs like 1234 are refused. After 5 wrong tries it waits 30 seconds, doubling up to 15 minutes. Tested.
- The PIN is stored only as a PBKDF2 hash (210,000 rounds) with a random salt. Tested: the PIN is not in the saved data.
- Fingerprint or face unlock through the phone (WebAuthn platform authenticator). Needs the installed app or https. Not testable in the headless browser.
- The screen blurs when the app goes to the background, so the app switcher doesn't show client details.
- Restoring a backup, turning off the lock or two-step login, and deleting the account all ask for the PIN.
- Forgot PIN: if signed in, your account password (and code) resets it. Without an account, the only way back in is to clear the device, then restore a backup.
- Locked backups: AES-GCM encryption with a key from your password (PBKDF2, 310,000 rounds). Tested: client details don't appear in the file and a wrong password is rejected.
- Accounts: 10+ character passwords with a strength meter, common passwords refused, forgot password by email, change password, sign out everywhere.
- Two-step login with an authenticator app (TOTP). Sign-in asks for the code before the account is used. Tested against a simulated Supabase. The server also refuses a token without the second step for users who turned it on (in the functions and in restrictive database policies).
- Stop sharing a job from its Send menu, with Undo. Share links stop working 183 days after your last update.
- Content Security Policy on the app and the share page: scripts only from the page itself, and network calls only to Supabase.

## Written and type-checked, not run against a live server (needs your Supabase project)
- Share server (`share` function): publish, photo upload, public page, replies with photos, inbox, revoke, rate limit, Plus check, server leak check
- Accounts and sync (merges record by record, newest edit wins)
- Delete account (removes records, pages, replies, photos and the user)
- Online AI with a Plus check on the server
All three functions pass `deno check`.

## Limited by platform
- Barcode scanning needs Android Chrome. iPhone and PCs type the code.
- Siri needs a one-time Shortcut (steps in Help). Android uses long-press shortcuts.
- Messenger can't be pre-filled. The app copies the message and opens Messenger.
- Email can't attach a PDF from a browser. Save the PDF, then attach it.
- Link previews show a general card, because the private token is never sent to the server in the address.
- Tax rules were checked on ato.gov.au on 15 Dec 2026 and are in `TAX` at the top of the script, with sources. Recheck each financial year.

## Needs your input
1. **Supabase:** create a project in Sydney, run `schema.sql`, deploy the functions (`supabase functions deploy share --no-verify-jwt`, then `delete-account` and `ai-helper`), and set `ANTHROPIC_API_KEY`. In the app (Detailed mode, Settings, Server) paste the URL, anon key, share page address and AI address. Put the share function address in `r.html`.
2. **Plus billing:** connect Google Play Billing and write `active_until` into the `plus` table from a webhook. Until then everyone gets the 14-day trial, checked on the server.
3. **Supabase Auth settings:** turn on Confirm email, minimum password length 10, leaked password protection (if your plan has it) and TOTP MFA. Set the Site URL and redirect URLs to your app address so reset links work. If you use a custom Supabase domain, add it to the Content Security Policy in both pages.
4. **Contact email** in `privacy.html` and `delete-account.html`.
5. **Your business details, ABN, bank details and logo** (in the app), and **your tax set-aside %** (confirm with your accountant).
6. **Google Play:** wrap with Bubblewrap as a Trusted Web Activity, then put your signing fingerprint in `.well-known/assetlinks.json`. Play needs 12 or more testers for a 14-day closed test.

## Patterns borrowed and improved
- **Job card with everything on it** (Fergus, Tradify): kept, but it opens as a summary with the next step first, and edits sit behind rows.
- **Offline** (ServiceM8 has it, Tradify less so): offline is the default, not a mode.
- **Client portal / online quote acceptance** (ServiceM8, Jobber): one private page per person, no login, and every reply waits for your review before anything changes.
- **Status board** (ServiceM8, Fergus): cut to four plain chips, with swipe to finish or park.
- **Job costing** (Fergus): kept, but always in an "only you see this" box and blocked from client output in code.
- **Dashboards** (QuickBooks): replaced with one hero number and a "Remind them" button. The rest sits in Detailed mode.
