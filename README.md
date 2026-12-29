# Mtebetiii Seminars planner

A Django web app where students register for Mtebetiii Seminars and Talks, pick the Stata, R and Python topics they want to learn, and book sessions with the tutor.

## What it does

- **Starter Pack (registration):** a new student gives their name, email, background and their level (1 to 5) in Python, R and Stata, and sets a password. The topic list stays hidden until they are logged in.
- **Curriculum picker:** a logged-in student ticks the topics they want from four tracks: Stata, R, Python and Capstone.
- **Login:** by email and password, or by a login link sent by email (valid for 15 minutes). After 5 wrong passwords, password login for that email is locked for 15 minutes.
- **Schedule:** students book sessions with the tutor; the tutor can book with any student. Both get a confirmation email with a link to an `.ics` file for their phone calendar. Sessions can be marked complete.
- **Assignments:** the tutor sets assignments (optionally linked to a topic or session, with a due date); students see theirs and tick them off.
- **Notes:** the tutor uploads notes with optional file attachments. As the code stands, a student sees only notes they own, and only the tutor can upload, so in practice only the tutor sees the notes page filled in.
- **Students overview (tutor only):** every student's topic picks, with a button that emails the student to say their picks have been noted.
- **Reminders:** a management command emails students about sessions in the next 24 hours.
- Light and dark theme.

## Data

There is no external data. The topic catalogue (19 topics across the four tracks) is defined in `core/management/commands/seed_topics.py` and loaded with `seed_topics`. Everything else (students, sessions, assignments, notes) is entered through the site.

## How to run

Requires Python 3.12 (see `runtime.txt`).

```bash
python -m venv venv
venv\Scripts\activate          # Windows; on macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_topics
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000. Locally the app uses SQLite (`db.sqlite3`), and emails such as login links are printed in the terminal instead of being sent.

**Making a tutor account:** register on the Starter Pack page, then log in to http://127.0.0.1:8000/admin/ with your superuser, open your record under Students and tick "Is teacher".

**Session reminders:**

```bash
python manage.py send_reminders                 # sessions in the next 24 hours
python manage.py send_reminders --hours-ahead 48
```

The repo does not schedule this command; run it by hand or from a scheduled job.

### Settings

Read from environment variables or a `.env` file (via `python-decouple`):

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Django secret key. Set this in production. |
| `DEBUG` | `True` by default. Set to `False` in production (this also turns on secure cookies). |
| `ALLOWED_HOSTS` | Comma-separated host names. Defaults to `*`. |
| `DATABASE_URL` | Database URL, for example Postgres. Defaults to local SQLite. |
| `BREVO_API_KEY` | Sends email through Brevo. Without it, email goes to the console. |
| `DEFAULT_FROM_EMAIL` | Sender address for emails. |
| `SENTRY_DSN` | Optional error reporting through Sentry. |

### Deployment

`Procfile` starts the app with `gunicorn data_notebook.wsgi`. Static files are served by WhiteNoise, so run `python manage.py collectstatic` as part of the build.

## Project structure

```
data_notebook/      Django project settings and URLs
core/               the app: models, views, forms, admin, URLs
core/management/    seed_topics and send_reminders commands
templates/          page templates (base layout and one per page)
static/img/         images
gate_curriculum.sh  one-off patch script; its change is already in core/views.py
```

## Author

[George Sichinga](https://georgesichinga.github.io)
