# aluuma.com

The public site for Aluuma: a home page, the privacy policy, the terms of use
for Aluuma Expenses, and three pages the Intuit developer portal asks for.

Plain HTML and one stylesheet. No build step, no scripts, no cookies.

| Page | Address |
|---|---|
| Home | `/` |
| Privacy policy | `/privacy/` |
| Terms of use (EULA) | `/terms/` |
| Launch URL for Aluuma Expenses | `/expenses/` |
| Connect or reconnect URL | `/expenses/connect/` |
| Disconnect URL | `/expenses/disconnected/` |

## Hosting

GitHub Pages, from the `main` branch, at the custom domain in `CNAME`.

DNS records for `aluuma.com`:

| Type | Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `sloops77.github.io` |

The mail records for the domain stay as they are.

## Changing a page

Edit the HTML and push to `main`. The header and footer are repeated in each
page, so change them in every file.
