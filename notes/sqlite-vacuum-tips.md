# SQLite Vacuum Tips

Quick notes from today's tinkering with SQLite maintenance.

## When to VACUUM

- After large deletes or updates that change the layout.
- When the database file size grows unexpectedly.
- Before backing up to reduce storage.

## Commands

```sql
VACUUM;
VACUUM INTO 'backup.db';
```

`VACUUM INTO` is handy for creating a compacted copy without locking the original for long.

## Observations

- `auto_vacuum` needs to be enabled before tables are created to have ongoing effect.
- Plain `VACUUM` requires free disk space roughly the size of the current DB.
- `PRAGMA freelist_count` helps decide if a vacuum is worth it.

## Next steps

Maybe script a weekly vacuum for the analytics sandbox and log the size savings.
