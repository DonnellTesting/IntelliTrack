# IntelliTrack

IntelliTrack is a Django application for tracking student on-the-job training (OJT). It includes role-based views for students, instructors, company supervisors, and administrators.

## Project layout

- `ojt_tracker/` — Django settings, URL routing, and WSGI/ASGI entry points
- `accounts/` — custom user model, login, profiles, and announcements
- `student/` — placements, progress records, and student pages
- `teacher/` — classes and instructor pages
- `companies/` — supervisor pages and timesheet workflows
- `admin_panel/` — application-specific administrator pages

## Local development

The configured database is SQLite at `db.sqlite3`. Setup notes, reset precautions, and known environment issues are in [DEVELOPMENT_SETUP.md](DEVELOPMENT_SETUP.md).

Typical commands, after resolving the setup issues documented there:

```bash
source venv/bin/activate
python manage.py migrate
python manage.py runserver
```

The login page is at `/login/`; Django Admin is at `/admin/`. The role dashboards are `/student/`, `/instructor/`, `/supervisor/`, and `/admin-dashboard/`.

## Current scope

The project has working account, class, placement, progress, and announcement models. Some administrator pages are placeholders, and role filters and migration history need review. Treat the development setup guide as current before rebuilding the database or creating test accounts.
