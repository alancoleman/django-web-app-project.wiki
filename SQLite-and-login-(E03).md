## SQLite
Later on in the process data will be stored in a PostgreSQL database. For now data will be stored locally in a SQLite database that is essentially a file in the directory. Whilst still only a file it can be edited using a GUI like DB Browser for SQLite. The SQLite database starts as empty.

## Migrations
During the server start command `python manage.py runserver` some unapplied migration errors appear that look something similar to this: `You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.`
`Run 'python manage.py migrate' to apply them.`

This is because there are no database tables available yet. To create the database tables run: \

`python manage.py migrate`


