# Seeding

Keep operator data outside the checkout. The CLI expects `files/` and `tasksheets/` beneath
`BOSS_SEED_DIR`, which defaults to `/data/seeding`. No content is included. Retain the source,
SHA-256 and redistribution permission for each file in your private deployment records.

After configuring the database, storage and gRPC endpoint, run the following from the built checkout.

```sh
BOSS_SEED_DIR=/path/to/approved/seeding npm run cli -- import seed
```

## Notes about seeding

1. Only files referenced by tasksheets are processed
2. Back up existing data first. The importer can replace files with matching data IDs.
3. Unencrypted task files must follow this syntax: `<DATA_ID>.<FILENAME>` - For example: `39015.Festival.byaml` (The name unused, but good practice to set it appropriately)
4. Encrypted task files must follow this syntax: `<DATA_ID>.enc.<FILENAME>` - For example: `39015.enc.Festival.byaml` (The name unused, but good practice to set it appropriately)
5. Tasksheets must follow this syntax: `1.<BOSS_APP_ID>.<TASKNAME>.taskheet.xml`
6. Seeding only adds and updates data. Tasksheets or files that are removed are not deleted.
