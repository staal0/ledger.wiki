## Try it with the demo household

You can try Ledger on your own machine, with a fictional household and no login. You need Docker (or Podman) and Go.

```sh
docker run -d --name ledger-demo-db -p 127.0.0.1:3306:3306 \
  -e MARIADB_DATABASE=ledger -e MARIADB_USER=ledger -e MARIADB_PASSWORD=ledger -e MARIADB_RANDOM_ROOT_PASSWORD=yes mariadb:lts

go build
export LEDGER_DB_DSN='ledger:ledger@tcp(127.0.0.1:3306)/ledger'
./ledger demo        # or "./ledger demo da" for Danish line names; give MariaDB ~20 s to start first
./ledger             # then open http://localhost:8080
```

- **What the demo adds:** three years of budgets, ending with the current year.
- **Real data is safe:** the demo refuses to run on a database that already has budgets, so it cannot mix into real data.
- **Local mode:** without login settings, Ledger runs in local mode. There is no login, and it is only reachable from your own machine.

## Run it for real

Ledger runs as one container next to a MariaDB database, with login through your identity provider (OpenID Connect, e.g. Pocket ID or Keycloak). The [README](https://github.com/staal0/ledger#readme) covers:

- **The settings** (environment variables).
- **The database.**
- **Roles.**
- **Setting up the identity provider.**

## Your first year

1. Open **Budget**. A year without a budget offers to create it: either empty, or as a copy of the year before, with or without its amounts.
2. Add lines with **+** next to *Income*, *Expenses* and *Allocation*, and type in the amounts.
3. Press **Save** (or Enter).

The next pages explain [[the budget|The budget]] page in detail.
