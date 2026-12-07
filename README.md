# ADIN JWT Inspector

A private, offline tool for reading JSON Web Tokens (JWTs) in plain words —
and spotting the risky settings hiding inside them.

![ADIN JWT Inspector screenshot](screenshot.png)

## Why it exists

Developers paste real tokens into random websites every day to see what's
inside them. That's a bad habit: a live token is a key to someone's account.
This inspector runs **100% in your browser** — one HTML file, no server, no
uploads, no tracking. Open it offline and it still works.

## What it does

- **Decodes** the header and payload (base64url, UTF-8 safe — Dari/Arabic
  names decode correctly), with the three token parts colour-coded.
- **Explains every claim** in simple words: `iss`, `sub`, `exp`, `iat`,
  `nbf`, `aud`, `jti`, `kid`, `role`, `scope`, and custom claims.
- **Tells you if the token is alive** — in date, expired, or not yet valid —
  with a live countdown and human-readable dates.
- **Runs security checks automatically:**
  - `alg: none` (unsigned, forgeable tokens)
  - empty or missing signature
  - missing expiry, or a lifetime longer than 30 days
  - secrets hiding in the payload (`password`, `api_key`, …)
  - missing issuer/subject, future issue time, suspicious `kid` paths
- **Sample token button** so you can see it work without a real token.
- Accepts a pasted `Bearer …` prefix, and can copy the payload JSON.

## Honest limits

Decoding is **not** verifying. Anyone can read a JWT payload — that's how
JWTs work. Only the server holding the secret/public key can verify the
signature, and this tool does not pretend to. It tells you what a token
*says* and whether its settings look safe.

## How to use

Open `index.html` in any browser. That's it — no install, no build step,
no dependencies. Or add `?demo=1` to the URL to load the sample token.

## Status

Working. Tested in headless Chrome: sample token decodes and shows
"IN DATE", an `alg:none` token with a password claim and no expiry is
flagged on six checks, expired tokens are caught, garbage input is
rejected, and Unicode payloads round-trip correctly. Desktop and mobile
layouts screenshot-checked.

Built by ADIN — [adin-company.netlify.app](https://adin-company.netlify.app)
