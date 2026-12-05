# Security Notes

## Intended use

COMA BANK is a local, client-side banking simulation only. It must not be used to store real credentials, personal identity data, or real financial information.

## Pre-publication review

- No obvious hard-coded API key, access token, client secret, or private-key assignment was detected by a basic pattern scan of `index.html`.
- No `eval()` or `new Function()` call was detected by the same scan.
- The HTML contains inline JavaScript and CSS and dynamically generated inline event handlers. A strict Content Security Policy cannot safely be added without a separate refactor; do not add a permissive CSP and assume it provides protection.
- Public market data endpoints and QR-library CDNs are third-party dependencies. Their availability and privacy practices are outside this repository's control.
- Browser storage is not a secure server-side vault. A user with device/browser access can inspect or modify local data.
- GitHub Pages is static hosting only; it does not make client-side balances authoritative or provide server-side authorization.

## Before accepting contributions

1. Never commit credentials, `.env` files, browser storage exports, screenshots containing personal data, or real account details.
2. Review dependency/CDN changes and pin versions.
3. Test the app in current Android Chrome and desktop browsers.
4. Treat every financial flow as simulated. Do not connect real payment rails or claim real banking capability without a properly designed and independently audited backend.
5. Report repository vulnerabilities privately to the repository owner rather than publishing sensitive exploit details.

## Scope

This is a preliminary static review, not a penetration test, dependency audit, or guarantee of security.
