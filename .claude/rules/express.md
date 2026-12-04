---
paths:
  - "app.js"
  - "bin/www"
  - "routes/**/*.js"
  - "views/**/*.hbs"
---
# Express and Handlebars

- Output user-written text (reviews, questions, names) with `{{ }}`, which HTML-escapes; `{{{ }}}` emits raw HTML,
  so use it only for trusted markup. A helper returning a `SafeString` must escape its inputs itself.
  Source: https://handlebarsjs.com/guide/expressions.html (checked 2026-12-01)
- `{{ }}` escaping covers HTML text, not JavaScript or URL contexts: don't drop values into inline scripts or
  `href`s unencoded. Source: https://handlebarsjs.com/guide/expressions.html (checked 2026-12-01)
- Set security headers with `helmet()` and turn off `x-powered-by`.
  Source: https://expressjs.com/en/advanced/best-practice-security.html (checked 2026-12-01)
- Sessions: a non-default cookie name, `httpOnly` and `secure` cookies, a real secret from the environment and a
  persistent store (this app uses `connect-mongo`). Source: https://expressjs.com/en/advanced/best-practice-security.html (checked 2026-12-01)
- Rate-limit failed logins per username and per IP. Source: https://expressjs.com/en/advanced/best-practice-security.html (checked 2026-12-01)
- Validate any user-supplied URL before `res.redirect`, and URL-encode query values you build into one
  (`/search/?type=…&name=…`). Source: https://expressjs.com/en/advanced/best-practice-security.html (checked 2026-12-01)
- Express 4 doesn't catch rejected promises: in an async handler, `catch` and call `next(err)`; every callback
  error path must end the response (`next(err)` or a render), never only `console.log`.
  Source: https://expressjs.com/en/advanced/best-practice-performance.html (checked 2026-12-01)
- No synchronous I/O (`fs.*Sync`) in request handlers; only at startup.
  Source: https://expressjs.com/en/advanced/best-practice-performance.html (checked 2026-12-01)
- Run with `NODE_ENV=production` outside development: it caches views and hides stack traces (`app.js` only shows
  them in development). Source: https://expressjs.com/en/advanced/best-practice-performance.html (checked 2026-12-01)
- Check dependencies with `npm audit`. Source: https://expressjs.com/en/advanced/best-practice-security.html (checked 2026-12-01)
