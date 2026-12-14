# transflow

Subscription-lifecycle saga — a Spring Boot 4 modular monolith orchestrating a Temporal
workflow through Kafka, on Postgres, served from Hetzner behind Caddy.

[Demo](https://transflow.raphaellee.de) ·
[Swagger](https://transflow.raphaellee.de/swagger-ui/index.html) ·
[Temporal UI](https://temporal.raphaellee.de) ·
[Kafka UI](https://kafka.raphaellee.de)

Where things live — each fact is written once, in the file named here:

- [`compose/`](compose/) — the stack that runs: Caddy routes, services, `.env.example`
- [`event-driven/`](event-driven/) — the service: source, migrations,
  [design record](event-driven/DESIGN.md), [ops notes and known limits](event-driven/README.md#ops-notes)
- [`.github/workflows/`](.github/workflows/) — how a push reaches the server

`raphaellee.my`, `raphaellee.eu` and their subdomains are redirects, except
`raphaellee.my/demo/`, which serves a separately deployed demo behind basic auth, with an
access log; the [Caddyfile](compose/caddy/Caddyfile) is the only place they are defined.
The demo has one account per person in `compose/caddy/demo-users` on the server (git-ignored),
one `username bcrypt-hash` line each, as in [`demo-users.example`](compose/caddy/demo-users.example);
make hashes with `caddy hash-password` and reload Caddy after a change.

Everything removed on 2026-10-25 is at tag `archive/pre-trim-2026-10-25`.
