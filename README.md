# Almoxarifado: inventory control with login

[🇧🇷 Leia em português](README.pt-BR.md)

![CI](https://github.com/Berzeruska/controle-estoque-flask/actions/workflows/ci.yml/badge.svg)

A web app for **stock in and stock out**, with **authentication**, built in Python and Flask.
Every movement is written to an **immutable ledger**. A product's balance is defined as the sum of its entries, and the app can prove this at any time.

![Dashboard](docs/painel.png)

> The interface is in Brazilian Portuguese; screenshots and identifiers follow it.

## Features

| Area | What it does |
|---|---|
| **Login** | *scrypt* password hashes, lockout after 5 failed attempts, 2-hour sessions, CSRF protection, `admin` / `operador` roles, password change |
| **First run** | On an empty database, the login screen becomes "create the first administrator", then disappears |
| **Products** | SKU, category, unit and minimum stock; search; status (`ok` / `baixo` low / `zerado` out); products are deactivated, never deleted |
| **Stock in / out** | Each entry records a document (invoice, order) and a reason; an outflow larger than the balance is refused |
| **Weighted average cost** | Inflows carry a cost, and outflows are valued at the running average automatically |
| **Reversal** | A wrong entry is never deleted. It is reversed with a reason, and both stay in the history |
| **Dashboard** | KPIs, products below minimum, 7-day flow, latest movements |
| **Reports** | Filters by product, type and period; CSV export that opens directly in Excel |
| **Audit** | `flask verificar-estoque` recomputes every balance from the ledger |

| A product's ledger | New movement |
|---|---|
| ![Ledger](docs/razao.png) | ![Movement](docs/nova-movimentacao.png) |

## Run it

Requires Python 3.10+.

```bash
git clone https://github.com/Berzeruska/controle-estoque-flask.git
cd controle-estoque-flask
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
flask --app wsgi seed --sim     # creates the database with demo data
flask --app wsgi run            # http://127.0.0.1:5000
```

| User | Password | Role |
|---|---|---|
| `admin@demo.com` | `Admin123` | administrator |
| `operador@demo.com` | `Operador123` | operator |

To start with an empty database, skip `seed`; the app will then ask you to create the administrator.

```bash
python -m pytest -v                     # 26 tests
flask --app wsgi verificar-estoque      # ledger audit
```

CI runs the tests on Python 3.11 and 3.13, then seeds and audits the ledger.

## Architecture

```
app/
├── __init__.py        app factory: config, extensions, blueprints, security headers
├── extensions.py      db (SQLAlchemy) and csrf, isolated to avoid circular imports
├── models.py          Usuario, Produto, Movimentacao
├── services/          BUSINESS RULES, which know nothing about HTTP
│   ├── usuarios.py      authentication, lockout, user creation
│   └── estoque.py       in, out, reversal, average cost, audit
├── routes/            WEB LAYER, which turns a form into a service call
│   ├── decorators.py    @login_obrigatorio, @admin_obrigatorio
│   └── auth, painel, produtos, movimentacoes, usuarios
├── cli.py             commands: seed, criar-admin, verificar-estoque
├── templates/         Jinja2
└── static/            hand-written CSS, no framework
config.py              dev / test / prod profiles
tests/                 pytest
```

The **route → service → model** split is the core idea. The rule "you cannot take out more than you have" lives in `services/estoque.py`, and it applies equally to the web form, to the `seed` command and to the tests.

## Technical decisions (and why)

1. **No plaintext passwords.** Only a salted `scrypt` hash is stored. If the database leaks, the attacker gets an irreversible digest, not the password the user probably reuses elsewhere.
2. **Same message and same timing for "unknown e-mail" and "wrong password".** When the e-mail does not exist, the password is still checked against a dummy hash. Otherwise, timing the responses would reveal which e-mails are registered (*timing-based user enumeration*).
3. **Lockout after 5 failures**, which makes brute force against one account impractical.
4. **CSRF token on every form.** A malicious site cannot make a logged-in browser submit "take out 500 units". For the same reason, logout is a `POST`, not a link.
5. **Security headers.** A `Content-Security-Policy` that allows only same-origin resources, so an injected script does not run, plus `X-Frame-Options: DENY` against clickjacking. That is why there is no CDN and no inline style; the cost field is hidden on outflows with CSS alone (`:has()`).
6. **Safe redirects.** `?next=` only accepts internal paths, so `https://evil.example` is ignored.
7. **Money as integer cents.** `0.1 + 0.2` in floating point is `0.30000000000000004`. Every amount is an `int` in cents, and parsing goes through `Decimal`. Average-cost outflows are rounded with integers only. When the whole stock goes out, it takes exactly the remaining value, so no cent is left orphaned.
8. **Immutable ledger.** Movements are never edited or deleted; mistakes are fixed by **reversal**. This is the principle behind double-entry bookkeeping (Luca Pacioli, 1494) and database logs: history is appended, never rewritten. `Produto.estoque` is only a cache of the sum, and `verificar-estoque` checks it.
9. **Optimistic concurrency.** Two operators take stock out of the same product at once. Both read "balance 10", both write "balance 7", and one outflow vanishes (*lost update*). A `versao` column makes SQLAlchemy emit `UPDATE ... WHERE id = ? AND versao = ?`. The late writer matches no row and gets `StaleDataError`, and the service retries with the fresh balance. There is a test for this.
10. **Defense in depth.** Besides validation in Python, the database itself enforces `CHECK (estoque >= 0)` and `CHECK (quantidade > 0)`. If the code ever fails, the database refuses.
11. **Deactivate instead of delete.** A product with history cannot disappear, or the ledger would lose its reference.

## Next steps

- Schema migrations with **Alembic** (today `create_all` is enough for SQLite)
- A JSON REST API reusing the service layer
- PostgreSQL + Docker for production
- Physical inventory counts with automatic adjustment entries
- Barcode scanning through the camera

## License

[MIT](LICENSE)
