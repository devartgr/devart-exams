# Roadmap notes

## Participation restrictions (next feature version)

Add explicit controls for who may take an exam (not implemented yet).

Planned options:

1. **Joomla Access** — restrict by Joomla access level / usergroup
2. **IP** — allow/deny by IP address or range
3. **Email + code** — Polls-style email verification code before starting
4. **reCAPTCHA** — Polls-style reCAPTCHA gate before start/submit

Reuse patterns already proven in DevArt Polls where practical.

## Cloudflare and page cache (site-ops)

### What must never be edge/page-cached

These responses are session-specific (attempt token, CSRF, personal score):

- Active exam: `start_exam=1` (and the SEF URL of that menu item while an exam is running)
- Result page: `view=result`
- Submit: `task=display.submit` / POST submit

Excluding only the submit URL is **not** enough.

### Joomla System – Page Cache

`plg_system_cache` does **not** honour component `Cache-Control: no-store` headers. It caches guest GET responses based on its own rules (guest + GET + empty message queue).

If that plugin is enabled, add **Exclude URLs** covering at least:

- `option=com_devartexams` (safest), or
- `start_exam=1` and `view=result` plus the exam menu item SEF path

Without this exclusion, a guest `start_exam=1` page (with another visitor’s attempt/CSRF token) or a `view=result` page can be served to the wrong guest.

### Cloudflare

- Prefer a bypass / Cache Level: Bypass for `option=com_devartexams` or the exam menu item, covering start, result and submit (including SEF URLs).
- Do **not** use an Edge Cache TTL / “cache everything” override that ignores origin `Cache-Control: no-store`.
- The public package/level **selection** landing (no `start_exam`) may be short-TTL cached when the component sends public headers; active exam and result remain `no-store`.
- Enable Joomla **Behind Load Balancer** / trusted proxies so `IpHelper` sees `CF-Connecting-IP`.
- Add a Rate Limiting rule on the submit endpoint; the in-app guard is session-based and can be bypassed by clearing cookies.
