# Wiki

plz read md file in branch about detail.
this is just a memo.

## Memo

get dump for backup:
```
pg_dump --table=statuses --column-inserts mastodon_production > backup.sql
```

To see all tables:
```
\dt
```

To see details about a table:
```
\d <TABLE_NAME>, like \d statuses
```

List toots from specific user:
```
SELECT * FROM statuses WHERE account_id = <ACCOUNT_ID>;
```

Quit psql
```
\q
```