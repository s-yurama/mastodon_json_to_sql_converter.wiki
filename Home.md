Welcome to the mastodon_json_to_sql_converter wiki!

memo:

get dump for backup:
```
pg_dump --table=statuses --column-inserts mastodon_production > backup.sql
```