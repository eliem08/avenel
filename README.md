# AVENEL

**Le dossier comptable mensuel, prêt à valider.** Monthly bookkeeping files for Moroccan accounting firms, ready for an accountant to approve.

A fiduciaire sends AVENEL a client company's monthly documents: supplier and customer invoices, receipts and bank
statements. AVENEL returns a review-ready file: every document registered and read, proposed journal entries linked to
their source, bank lines matched, problems listed, and an export the firm imports into Sage 100 or Odoo once an
accountant has approved it. The firm's own software stays the legal set of books (Loi 9-88). AVENEL is the
preparation layer.

## For buyers

**Who it's for:** Moroccan fiduciaires and in-house finance teams that prepare monthly files for many client companies
and want their staff reviewing instead of typing.

**What the firm gets**

- **Secure intake** from the firm's console and a client portal, with virus scanning and write-once originals.
- **Reading and checks**: OCR and field extraction, duplicate detection, invoice compliance checks (CGI art. 145) and
  TVA treatment proposals.
- **Balanced journal proposals** on the CGNC chart, each line linked to its evidence on the page.
- **Bank reconciliation**, including TVA withheld at source, and lettrage of customer and supplier accounts.
- **Accountant approval** with MFA and separation of duties. Only a registered professional (Loi 15-89 or Loi 127-12)
  can approve, and the approval is bound to the exact content exported.
- **Export** to Sage 100 and Odoo, plus an evidence pack for every file.
- **Safety by design**: every tax rate and threshold comes from a versioned Moroccan rule pack, and no rule is used until
  a Moroccan expert has signed it. Each firm's data is isolated twice, in the application and in the database.

**Pricing model:** the firm pays per completed monthly file. Pilot pricing is agreed per firm.

**Where it stands** (full detail in [`docs/IMPLEMENTATION_STATUS.md`](docs/IMPLEMENTATION_STATUS.md)):

| Ready | Still open before go-live |
|---|---|
| Intake, storage, OCR, validation, duplicates, journal proposals, bank reconciliation, lettrage, approvals, Sage and Odoo export, audit chain | 40 tax rules await a Moroccan expert's signature and stay disabled ([`docs/expert-register.md`](docs/expert-register.md)). No AI reading provider is connected yet. Accuracy on real client documents and a round-trip import into a real Sage or Odoo are not measured yet. |

**Get in touch:** [request a demo or a pilot](https://github.com/eliem08/avenel/issues/new?title=AVENEL%20pilot&labels=sales).
A 10-minute demo script is in [`docs/demo/DEMO.md`](docs/demo/DEMO.md); the pilot go-live checklist is in
[`docs/pilot/go-live-checklist.md`](docs/pilot/go-live-checklist.md).

**Licence:** proprietary. See [LICENSE](LICENSE).

## For developers

Read [`ARCHITECTURE.md`](ARCHITECTURE.md) before changing anything: it is the binding specification, and Part A lists
the rules every change follows. Agent instructions are in [`CLAUDE.md`](CLAUDE.md) and [`AGENTS.md`](AGENTS.md).

**Stack:** Python API and worker (`apps/api`, `avenel/`) on PostgreSQL 16 with forced row-level security, Keycloak for
login, ClamAV, local OCR; React, Vite and TypeScript web app (`src/`); Moroccan rule pack in `jurisdiction/ma/`.

```bash
docker compose up -d            # API, worker, PostgreSQL, Keycloak, ClamAV
npm ci && npx vite --port 5173  # web app on http://localhost:5173
make test                       # Python tests (real PostgreSQL)
make lint typecheck             # ruff, guards (no tax literals, migration hashes), mypy
make web-test web-typecheck     # front-end unit tests and type check
make e2e                        # Playwright browser tests
```

More: runbooks in [`docs/runbooks/`](docs/runbooks), decisions in [`docs/adr/`](docs/adr), security notes in
[`docs/security/`](docs/security).
