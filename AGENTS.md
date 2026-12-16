# Agent notes — Bank Of Dubia (BOD)

## What this app is
Laravel 8 banking/fintech demo app (originally `sefton-pro-script`), rebranded to
"Bank Of Dubia" and running in production on Render.

## Where it runs
- Site: https://dubaicb.com (apex) + www redirect. TLS via Render (Google Trust Services).
- Render web service: `srv-dcbdo2c9v7es738es4c0` (name `bank-of-dubia`, Frankfurt, Starter, Docker, autoDeploy).
- Render MySQL private service: `srv-dcbdgo7avr4c73arjdng` (`sefton-mysql`).
- Deployed repo/branch: `olybless89-cyber/zirat-loan-app` @ `bank-of-dubia`.
  `main` on that repo is unrelated and must not be touched.
- Build: `Dockerfile` (php:8.1-apache) + `docker-entrypoint.sh` (migrates on boot, `php artisan admin:ensure`).
- Assets are served from the repo root (not `public/`); `.htaccess` blocks `.json`, hence
  `resources/manifest.webmanifest` served by a route in `routes/web.php`.

## Admin / mail
- Admin login: `/auth/login` (not `/admin/login`).
- Webmail UI: `/admin/dashboard/mail` (Resend-backed, inbound webhook `POST /api/webhooks/resend/inbound`).
- Inbound processing is queued via `app/Jobs/ProcessInboundEmail.php` + `dispatchAfterResponse()`.
- Customer mail goes through `app/Services/Mail/SystemMailer.php` (Resend + `mail_messages` audit row).
- Deposit emails: `app/Observers/DepositObserver.php` fires on `Deposit::created` (all channels),
  `ManageDepositController::pdeposit()` sends the approved stage after the status update.

## Mail transport
- Two independent paths. `SystemMailer` posts to the Resend API and records `mail_messages`
  (deposit alerts, admin compose). Everything else uses Laravel's `Mail::` facade: welcome,
  password reset, contact form, withdrawals, ROI, subscriptions.
- `Mail::` sends need `MAIL_MAILER=smtp`; on Render that is Resend SMTP (`smtp.resend.com:465`,
  user `resend`, password = Resend API key, `MAIL_FROM_ADDRESS=admin@dubaicb.com`). With
  `MAIL_MAILER=log` every alert is written to the log file and never delivered.
- Admin alert recipient is `Settings::contact_email`. If it is blank the mail is silently
  dropped, so the contact handlers check it and return an error instead of a false success.

## Live chat (Smartsupp)
- Widget lives in `resources/views/layouts/livechat.blade.php`, included by 8 layouts
  (`app`, `auth`, `base`, `dash`, `dash2`, `guest`, `guest2`, `dashtransfer`). Tawk/Tidio/WhatsApp
  hooks exist in some layouts but are unset in production, so Smartsupp is the only live widget.
- The partial tags each chat with the signed-in customer and wipes the widget's
  localStorage/cookies when the account behind the browser changes (`bod_chat_account` marker)
  or a logout form is submitted, so one customer never resumes another's conversation.
  Guests are deliberately left alone so their chat survives navigation.

## Gotchas
- `dispatchAfterResponse()` returns void. Chaining `->onConnection()` on it throws
  `Call to a member function onConnection() on null` — the terminating callback is already
  registered, so the mail still sends but the request 500s. Pin the connection with
  `$this->connection = 'sync';` in the job constructor instead.
- `QUEUE_CONNECTION=sync` in production, so queued jobs run inline; no worker needed.
- Every deploy invalidates sessions; re-login and re-fetch the CSRF token before POSTing.
- PHP CLI is present in this sandbox (apt `php8.4`); `composer`/`vendor/` are not.
  `php -l` will not catch trait property conflicts, so verify any class property that a
  `Queueable`/`Dispatchable` trait also declares.
- `ManageWithdrawalController::pwithdrawal()` overwrites `created_at` with `$request->date`
  (null when the form field is blank), so approved/rejected withdrawals lose their real date.
- Deploy polling: `GET /v1/services/{id}/deploys?limit=1` then poll the deploy until `live`.

## Secrets
Credentials (Render API key, Resend key, admin password, DB passwords) were pasted into the
original conversation and are in `conversation_*.zip`. They are NOT stored in this file.
Rotate them: the Render key and Resend key were shared in plain text.
