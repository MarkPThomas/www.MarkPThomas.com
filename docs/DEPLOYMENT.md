# MarkPThomas.com revival — deployment checklist (Ploi VPS)

Status: pre-signup preparation only. No host, DNS, or credential changes made yet.

## Before signup
- [ ] Rotate every credential that was committed in the old `config.development.php` files
      (public repo history still contains them; removal from HEAD is not enough):
      Piwigo admin password, SMTP password, Pusher secret, reCAPTCHA secret,
      YouTube API tokens (BROWSER/SERVER), Google Maps API key,
      ENCRYPTION_KEY / HMAC_SALT (note: rotating these invalidates existing
      encrypted data / sessions / password-reset tokens — plan accordingly).
      Restrict new Google API keys by HTTP referrer / IP.
- [ ] Decide: scrub git history (git filter-repo + force-push) or make repo private.
      Either way, rotation above is required; scrubbing alone does not un-leak.
- [ ] Confirm most-recent DB source (2018 dumps vs mySQL.zip) and photo set (~33 GB).

## Server (Ploi Pro + VPS)
- [ ] PHP 8.2+ FPM with extensions: pdo_mysql, mbstring, xml, curl, gd (or ImageMagick), intl, zip.
- [ ] MySQL 8 / MariaDB; separate DB + user per app (site CMS, Piwigo); DB/Redis not public.
- [ ] Sites: legacy PHP subsites, Piwigo as separate site/subdomain, staging site first.
- [ ] Nginx (Ploi) does not read .htaccess: translate rewrite rules, set
      `fastcgi_param APPLICATION_ENV production;`, deny access to
      `application/`, `vendor/`, config files, and uploads PHP execution.
- [ ] SSL via Ploi/Let's Encrypt; Cloudflare DNS/WAF in front if desired.
- [ ] Backups: provider backups + offsite copy in separate account; test a restore.

## App setup per subsite (main, mountaineering, coding, maps-gis)
- [ ] `composer install --no-dev` in subsite dir (main/composer.json added 2026-12-27).
- [ ] Copy `application/config/config.production.example.php` to
      `config.production.php` (gitignored), fill every CHANGE_ME placeholder
      with NEW rotated credentials. Never commit the filled file.
- [ ] Import MySQL dump; update DB name/user/password in config to match.
- [ ] PHP settings production-safe (see root php.ini): display_errors Off, log_errors On.
- [ ] Writable dirs only where needed (avatars/uploads/cache); no PHP execution there.
- [ ] Smoke test: home, login, registration captcha, contact form mail, trip reports, photos.

## DNS / go-live
- [ ] Lower TTL at GreenGeeks ahead of cutover; point A/AAAA (or Cloudflare) at VPS.
- [ ] Verify HTTPS, redirects www<->apex, mail SPF/DKIM/DMARC for SMTP sender.
- [ ] Monitor logs first days; keep old host/DNS values recorded for rollback.

## Later
- TypeScript/React PWA gradual conversion; mark.ly monorepo is the started successor.
- Photos to S3/R2 when Piwigo is wrapped/replaced.
