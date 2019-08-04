Ok, I know the learner already knows postgres so we'll just cover psycopg2

- Installation madness
- Connect to a DB, libpq DSN and env vars:
  - https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING
  - https://www.postgresql.org/docs/current/libpq-envars.html
- Connection context manager that does a commit instead of closing
- `connection.cursor`, `cursor.execute`
- `cursor.fetchone`/`fetchmany`
- Dict cursor

Exercise:

- ? Have fun ? Play with it ?
