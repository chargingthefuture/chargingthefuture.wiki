# Formance Ledger Migration to Railway

## What Shipped

The Formance ledger now runs on Railway instead of Render. We also updated the backup and restore workflows to use Railway's Postgres database.

The entrypoint script now reliably bootstraps itself when the ledger starts, and the build process rebuilds the image when the entrypoint changes — not just when the Dockerfile changes.

## Why It Matters

Running on Railway reduces hosting costs. The backup and restore workflows are simpler now that they point at one database. The bootstrapping fix means the ledger starts cleanly every time, with no manual intervention needed.

Code lives at https://github.com/chargingthefuture/chargingthefuture.
