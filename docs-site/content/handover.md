# Handover

For the assistant who is leaving, and the one arriving. [Semester
reset](semester-reset.html) covers wiping the *data* between cohorts; this page covers
moving the *accounts* when the person changes.

Do these in order. Steps 1–3 each need the other person to accept something, two of them
on a 24-hour clock; everything after that is work the successor can do alone.

## Production inventory

What runs where today. Everything here except the secrets can be checked from outside —
`curl` and `nslookup` are enough — so if a row disagrees with reality, reality wins and
the row gets fixed.

| Asset | Where | Value |
|---|---|---|
| Repository | GitHub | [github.com/Nengeldir/AlgoExpert](https://github.com/Nengeldir/AlgoExpert) — see [step 2](#2-the-github-repository) |
| Railway project | Railway | Project ID `88a15344-306b-4caf-bf0b-7e08e0aa683a` — three services: backend, frontend, docs |
| Backend URL | Railway | `https://expert-algobackend-production.up.railway.app` (no custom domain) |
| Frontend URL | Railway | `https://www.expertvote.ch` (Railway hostname `expert-algofrontend-production.up.railway.app`) |
| Docs URL | Railway | `https://docs.expertvote.ch` — this handbook |
| Custom domain | Infomaniak | `expertvote.ch` — records in [step 3](#how-it-is-wired) |
| `ADMIN_TOKEN` | Railway variables | Never write it here — hand it over separately |
| Cron jobs | cron-job.org | 5 jobs, see [Cron setup](cron-setup.html). Predictor tick enabled? _(fill in)_ |
| YouTube key | Google Cloud | Not handed over — the successor creates their own ([step 4](#4-what-the-successor-recreates)) |
| Email | Resend | Sending domain `expertvote.ch` (verified on the apex, not a `mail.` subdomain). Not handed over — the successor sets up their own account ([step 4](#moving-resend-to-the-successor)) |

> **Danger:** Do not commit the admin token, the JWT secret, or any API key to the
> repository — including into this table. Hand secrets over in person, or through a
> password manager, and rotate them afterwards regardless.

### State of the live predictor

The predictor's configuration freezes on its first tick and can never be retuned — see
[Live predictor](predictor.html). Before handing over, find out which state each series is
in and tell the successor, because it decides whether the predictor cron job may be
switched on:

```bash
curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "https://expert-algobackend-production.up.railway.app/admin/predictor/season?series=smi"
# "locked": true  -> the season has been committed; the ledger is history, leave it alone
# "locked": false -> nothing committed yet; the first tick will freeze the expert pool
```

Repeat with `series=youtube`.

## 1. The Railway project

This is the only asset that holds irreplaceable state: the SQLite database on the `/data`
volume. Everything else can be rebuilt from the repository in an afternoon.

Two ways forward.

### Option A — transfer the project (recommended)

The project moves whole: services, variables, volume, custom domains, deploy history. No
downtime, no redeploy, no DNS change.

**Requirements:** both accounts need an active **Hobby or Pro plan** — Railway will not
transfer a project into or out of a free/trial account. Hobby is $5/month, and the
successor pays for the project's usage from the moment they accept.

1. The successor creates a Railway account and subscribes to Hobby.
2. You: *Project Settings → Members* → invite them by email.
3. Once they have joined, click the **three dots** next to their name → **Transfer
   Ownership**.
4. They receive a confirmation email and have **24 hours** to accept. Miss the window and
   you start over.

**What does not transfer:** account credits. They are tied to the account, not the
project — spend or write off anything you have left before transferring.

After they accept, verify rather than assume:

```bash
curl -s https://expert-algobackend-production.up.railway.app/health
# {"status":"ok"}
```

Then check that the `/data` volume is still attached (*backend service → Variables →*
`DATABASE_PATH=/data/app.db`, and *Settings → Volumes*) and that the question list at
`/admin/questions` still shows the semester's history. A project whose volume detached
looks perfectly healthy and has an empty database.

### Option B — redeploy from scratch

Right choice if the successor is starting a new course rather than continuing yours, or if
neither of you wants a paid plan on the other's account.

1. They follow [Deployment → First deploy, in order](deployment.html#first-deploy-in-order)
   in their own Railway account.
2. You take a backup — see [Semester reset → Backing up
   first](semester-reset.html#backing-up-first) — and hand over the `.db` file and the CSV
   export. The CSV is what the analysis consumes; the `.db` is the complete record.
3. If they want the old data live, they copy the `.db` onto the new volume and restart.
   Otherwise the app creates an empty schema on first boot and they start clean.
4. The public URLs change, so `CORS_ORIGIN`, `VITE_API_URL`, the five cron job URLs, and
   the domain's DNS records all need updating.

> **Warning:** `VITE_API_URL` is baked in at **build time**. Setting it after the frontend
> has deployed does nothing — set it, then redeploy, or the new frontend will keep calling
> the old backend.

## 2. The GitHub repository

Railway builds all three services from this repository and redeploys on every push to
`master`. Whoever controls the repository controls what goes to production, so it should
end up with the person who runs production.

### Option A — transfer it (recommended)

1. You: repository *Settings → General → Danger Zone → Transfer ownership*, and enter
   their GitHub username.
2. They accept the transfer from the email GitHub sends them. The request **expires after
   a day**.

History, issues and branches come along, and GitHub redirects the old URL, so existing
clones keep working. Still, update them, because the redirect breaks the day anyone
creates a new repository at the old name:

```bash
git remote set-url origin git@github.com:<new-owner>/AlgoExpert.git
```

Then change `repo` in `docs-site/site.config.mjs` to the new URL.

> **Warning:** Railway reads the repository through its GitHub app, which is installed
> per GitHub account. After the transfer, open each of the three services (*Settings →
> Source*) and confirm the repository is still connected, then push a trivial commit and
> watch all three deploy. If a service has lost its source, the successor installs the
> Railway GitHub app on their account, grants it this repository, and reconnects the
> service. Do this after the Railway transfer, so it is their app installation that ends
> up wired in, not yours.

### Option B — add them as a collaborator

*Settings → Collaborators → Add people*. They can push, which is enough to deploy, but the
repository's settings and its existence stay tied to your account. Fine for an overlap
semester; transfer it once you step away.

## 3. The domain

The domain is registered at [Infomaniak](https://www.infomaniak.com). Moving it to the
successor's Infomaniak account is an **internal Organisation-to-Organisation transfer** —
not a registrar transfer. There is no EPP/auth code, no 60-day lock, no DNS change, and no
interruption to the service.

### How it is wired

Railway serves the custom domains; Infomaniak holds DNS (`nsany1/nsany2.infomaniak.com`).
The zone for `expertvote.ch` currently contains:

| Name | Type | Points at | Purpose |
|---|---|---|---|
| `expertvote.ch` (apex) | Web redirection | `https://www.expertvote.ch` (301) | Bare domain works too |
| `www` | `CNAME` | `9wdrmlrv.up.railway.app` | Frontend |
| `docs` | `CNAME` | `nj4q8sue.up.railway.app` | This handbook |
| as issued by Railway | `TXT` | as issued by Railway | Proves ownership of `www` and `docs` |
| `send` | `MX` + `TXT` | Resend's bounce host, SPF | Email — see [External services](external-services.html#resend) |
| `resend._domainkey` | `TXT` | DKIM public key | Email signing |
| `_dmarc` | `TXT` | `v=DMARC1; p=none; rua=mailto:…` | Reports go to the **outgoing** maintainer — change it |

The backend has no custom domain: the frontend calls it at its `*.up.railway.app` address.

Both Railway records per hostname are required. **If the `TXT` record is missing, the
domain returns `404` even after the `CNAME` resolves correctly** — Railway will not serve a
domain it has not verified. Railway issues the Let's Encrypt certificate automatically
once verification passes, usually within the hour.

> **Note:** Infomaniak does **not** support `ALIAS` or `ANAME` records, and DNS forbids a
> `CNAME` at the zone apex. So the bare domain cannot point at Railway directly — which is
> why `expertvote.ch` is a web redirection to `www` rather than a record pointing at
> Railway. This is a property of the registrar, not a mistake in the setup; do not spend an
> afternoon looking for the ALIAS option.

### Transferring it between Infomaniak accounts

You must be an **Administrator or Legal Representative** of the Organisation that holds
the domain; the receiver needs administrative rights on theirs.

**You:**

1. Open the [product transfers
   page](https://manager.infomaniak.com/v3/ng/admin3/accounts/transfers/list) in the
   Infomaniak Manager.
2. **Transfer products** → select the domain → accept the conditions → **Transfer**.
3. Choose how to deliver it: copy the transfer link, email it, or pick the destination
   Organisation directly if you can already see it.

**Them:**

1. Log into the Manager for the receiving Organisation.
2. Open the transfer link, select the destination Organisation, accept the conditions,
   click **Receive the product**.

**What is lost in the transfer:** users who currently have access (they lose it), work
groups and any rights granted through them, and the invoice history — invoices stay with
the original Organisation. The DNS zone, the records, and the registration itself all move
intact.

> **Note:** Moving the product between Organisations is not the same as changing the
> **registrant** (the legal owner contact on the WHOIS record). If the successor also needs
> to become the registrant, that is a separate operation in the domain's settings and
> triggers its own validation email. For a course handover, moving the product is usually
> enough.

### The alternatives

- **Keep it yourself and add them as a user** on your Organisation. Fine for a term, but
  it means the domain silently depends on your account continuing to exist.
- **Leave Infomaniak entirely** — that is a real registrar transfer: request the transfer
  code (*domain → Transfer code*), hand it to the new registrar, wait out the standard
  transfer window. Only worth it if the successor already has a registrar they prefer.
- **Drop the domain** and use the `*.up.railway.app` URLs. Free and instant, but then
  `CORS_ORIGIN`, `VITE_API_URL`, the cron URLs, and the Resend `EMAIL_FROM` all have to
  change, and every bookmark and QR code from the previous semester dies.

## 4. What the successor recreates

These take about twenty minutes in total and do not need anything from you except the
knowledge that they exist.

| Service | What to do | Where |
|---|---|---|
| Google Cloud / YouTube key | Create fresh on their own Google account | [External services](external-services.html#youtube-data-api-key) |
| cron-job.org | Create an account, recreate the five jobs | [Cron setup](cron-setup.html#creating-the-jobs-step-by-step) |
| Resend | Start fresh on their own account — in the order [below](#moving-resend-to-the-successor) | [External services](external-services.html#handing-resend-over) |
| VAPID keypair | **Do not regenerate** — keep the existing values | [External services](external-services.html#the-vapid-keypair) |

Delete your own YouTube key and cron-job.org jobs once theirs are confirmed working. Two
sets of cron jobs hitting the same endpoints is harmless — every endpoint is idempotent —
but it doubles the noise and leaves your account holding a live admin token.

When recreating the predictor job, copy its **enabled/disabled state** from yours, not
just its URL — see [State of the live predictor](#state-of-the-live-predictor).

### Moving Resend to the successor

`expertvote.ch` is verified in the outgoing maintainer's Resend team, and Resend lets a
domain be verified in only one team at a time. So the order is fixed:

1. **Them:** create a Resend account (free tier is enough — check the
   [daily cap](external-services.html#the-free-tier-and-why-it-matters-here) against the
   cohort size).
2. **You:** *Domains → expertvote.ch → Delete* in your team. **Email stops working from
   here** until step 5 — password resets and question announcements fail. Pick a day with
   no question running, or do steps 2–5 in one sitting.
3. **Them:** *Domains → Add Domain* → `expertvote.ch`. Resend shows a fresh set of records.
4. **Them:** in the Infomaniak DNS zone, replace the `send` `MX`/`TXT` and
   `resend._domainkey` `TXT` records with the new values (the DKIM key changes; the old
   one is now dead). Click **Verify** in Resend.
5. **Them:** create an API key (*Sending access*) and set it as `RESEND_API_KEY` on the
   Railway backend. `EMAIL_FROM` stays as it is — the domain did not change. Railway
   redeploys automatically.
6. **Them:** confirm with a real password reset to a real address.

Step 4 needs DNS access, so do this **after** the [domain transfer](#3-the-domain) — or
you make the DNS edit yourself while you still hold the zone.

### Personal addresses that outlive you

A few settings carry an email address rather than an account, so no transfer moves them.
Nothing breaks if they are left alone, which is exactly why they get left alone:

- **`_dmarc` record** — its `rua=` address receives the daily DMARC aggregate reports. Point
  it at the successor (Infomaniak DNS zone), or you keep receiving reports about a domain
  you no longer run.
- **`VAPID_SUBJECT`** on the Railway backend — the `mailto:` contact push services use if
  something goes wrong. Safe to change at any time: subscriptions are bound to the VAPID
  *keys*, not to the subject.
- **cron-job.org failure alerts** go to the account's address, which is one more reason
  the successor recreates the jobs on their own account rather than inheriting yours.

## 5. Rotate the secrets

Do this **after** the transfer, not before, or you will lock the successor out of a project
they have not received yet.

- **`ADMIN_TOKEN`** — your admin access dies the moment it changes. Then update the
  `Authorization` header on all five cron jobs, or they start returning `403`. This is the
  single most forgotten step of the whole handover.
- **`JWT_SECRET`** — logs every student out. Harmless if the accounts are being wiped
  anyway.
- **`YOUTUBE_API_KEY`, `RESEND_API_KEY`** — replaced with the successor's own.
- **`VAPID_*` keys** — leave alone (`VAPID_SUBJECT` is not a secret, see above).

See [Semester reset → Generating a good
secret](semester-reset.html#generating-a-good-secret) for the one-liners.

> **Danger:** cron-job.org disables a job automatically after **25 consecutive failures**.
> Rotate the admin token without updating the jobs and they will fail silently for a couple
> of hours, then switch themselves off. Re-enabling them is a manual click that nobody
> knows to make, because the symptom is simply that no question appeared this morning.

## Handover checklist

1. Backup taken, and **verified readable** — not just downloaded.
2. Predictor state recorded for both series (`locked` or not) and passed on.
3. Railway project transferred and accepted, or redeployed and confirmed serving.
4. `/health` returns `ok`, the `/data` volume is attached, and past questions are visible.
5. Repository transferred and accepted; all three Railway services still deploy on push.
6. Domain transferred; `www` and `docs` still resolve, HTTPS still valid, the apex still
   redirects.
7. Successor's YouTube key set and `/admin/youtube/suggest` returns a pair.
8. Successor's cron jobs created, and each enabled one **fired successfully at least
   once** — see [Cron setup → Verifying](cron-setup.html#verifying-the-jobs-work).
9. Email sending confirmed with a real password reset to a real address.
10. `_dmarc` report address and `VAPID_SUBJECT` changed to the successor's.
11. `ADMIN_TOKEN` and `JWT_SECRET` rotated, and the cron jobs updated with the new token.
12. Your old cron jobs and API keys deleted.
13. The _(fill in)_ cells of the inventory completed, secrets shared out-of-band.
14. Successor has registered a test account, voted, and resolved a question end to end.

## Next

→ [Lecture day](lecture-day.html): turning a semester of votes into the live session.
