## MVP Scope

A double-entry ledger API built with Rails 8 (API mode) and PostgreSQL. It moves
money between accounts while keeping every transaction balanced and auditable.

### In scope

- **Accounts:** create, view and list. Each has a type, currency, balance and
  overdraft rule.
- **Transfers:** each posts balanced debit and credit entries in a single
  database transaction.
- **Reversals:** a new opposing transaction linked to the original. A transfer
  can be reversed only once.
- **Balances and history:** current balance, plus paginated entries with date filters.
- **API access:** API key authentication (keys stored hashed), per-owner data
  access, rate limiting and consistent JSON errors.
- **Delivery:** OpenAPI docs, CI, and a live demo using fake data only.

### Guarantees

- Debits equal credits in every transaction.
- Money is stored as integer cents, never floating point.
- Posted transactions and entries cannot be edited or deleted.
- Accounts that disallow overdraft never go negative.
- Retrying a request with the same idempotency key returns the original result.
  Reusing a key with a different payload is rejected.
- Concurrent transfers lock accounts in a consistent order to prevent deadlocks.

### Out of scope

- Real money movement, bank or payment processor integrations
- Currency conversion (both sides of a transfer use the same currency)
- Web UI and end-user accounts
- Holds, pending transactions, fees and interest
- Compliance features such as KYC or AML
- Nightly reconciliation and signed webhooks (planned after the MVP)

### Definition of done

- All endpoints covered by request specs, with CI passing
- 100 simultaneous transfers cause no overdraft, lost money or deadlock
- Parallel requests with one idempotency key create exactly one transaction
- Live demo deployed over HTTPS and verified