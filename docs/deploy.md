# Deploy: nn-boss

Fork of Pretendo's `BOSS` (AGPL-3.0), moved to the `account.v2` gRPC contract that OpenPak's
Wii U/3DS adapter ([`nn-account`](../../nn-account)) serves, and pointed at
[`nn-friends`](../../nn-friends). Image: `ghcr.io/openpak/nn-boss` on tag; settings in
`example.env`. Supply signing material privately at runtime. Without it the service
runs but cannot sign SpotPass content. Keep signing material out of Git and image builds.

## Seed data

The server image contains no tasksheets or task files. Normal startup uses the configured
database and storage. Seeding is a separate operator action. Mount an approved seed directory
read-only and set `BOSS_SEED_DIR` to its path inside the container (default `/data/seeding`).
See the [seed layout](../seeding/README.md). Confirm permission for each file before import.

## Account erasure

`DELETE /internal/accounts/{account_id}/data` with `Authorization: Bearer $ACCOUNT_ERASE_KEY`, on a separate
listener `ERASE_ADDR` (default `:9099`; container network only, never published). It answers
`{"service":"nn-boss","rows":N}`. Without `ACCOUNT_ERASE_KEY`, or without
`PN_BOSS_CONFIG_OPEN_PAK_CORE_HOST`/`_PORT`/`_KEY` (the core's internal gRPC, as for nn-friends), it is not served.

The account's PIDs are the wiiu/3ds links the core holds plus the PID nn-account resolves, so the website must
erase nn-boss before nn-account and before the core finalises. Erased: the StreetPass mailbox (`CECData` and its
stored payloads, `CECSlot`). Kept: tasks and SpotPass files, which are operator-published content; their
`creator_pid` is set to 0. Repeat calls return 0 rows. `npm test` runs the unit tests; the database tests run when
`PN_BOSS_TEST_DATABASE_URL` points at a throwaway Postgres.


## Postgres (v0.3.0)

Database `boss`, role `boss`, set through `PN_BOSS_CONFIG_DATABASE_URL`. If it is unset the service logs the
error and exits. Tables are created by the start-up migrations. To import old Mongo data once:

```
mongosh boss --quiet --eval 'db.tasks.find().sort({_id:1}).forEach(d => print(EJSON.stringify(d)))' > tasks.ndjson
# likewise files-wup, files-ctr, cecdatas, cecslots; and db.identitycounters into counters.ndjson
node scripts/migrate-from-mongo.cjs <dir>
```

Rollback: pin `Image=ghcr.io/openpak/nn-boss:0.2.0` in the quadlet and restore
`PN_BOSS_CONFIG_MONGO_CONNECTION_STRING`; restart `openpak-nn-boss`. Content published after the cutover would
have to be re-seeded (`npm run cli -- seed`).

## Process termination

Send `SIGTERM` or `SIGINT` and allow at least ten seconds before forcing a stop.
Allow active requests up to six seconds to finish. Long-lived connections can close at the deadline.
Check the service logs before retrying interrupted writes.
