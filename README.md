# aluuma.com

The public site for Aluuma is one home page. Under `/expenses/` are the pages
the Intuit developer portal asks for on behalf of Aluuma Expenses, a private
app: its privacy policy, its terms of use, and its launch, connect and
disconnect pages. Nothing on the home page links to them, and each asks search
engines not to list it.

Plain HTML and one stylesheet. No build step, no scripts, no cookies.

| Page | Address |
|---|---|
| Home | `/` |
| Launch URL for Aluuma Expenses | `/expenses/` |
| Privacy policy for Aluuma Expenses | `/expenses/privacy/` |
| Terms of use for Aluuma Expenses (EULA) | `/expenses/terms/` |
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
