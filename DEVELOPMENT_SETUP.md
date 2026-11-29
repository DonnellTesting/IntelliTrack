# IntelliTrack local development

This guide covers the current local Django project. It records known setup issues so a fresh database is not created against an incomplete or inconsistent environment.

## Current setup notes

- Django settings point to the root-level `db.sqlite3` SQLite database.
- User roles defined in `accounts/models.py` are `student`, `instructor`, `company`, and `admin`. The UI calls `instructor` a teacher and `company` a supervisor; there is no separate supervisor role.
- `student/models.py` imports `multiselectfield`. It is in `requirements.txt`, but the existing `venv` was missing the package during the last environment review.
- `requirements.txt` pins Django 5.2.9, while the existing virtual environment previously reported Django 4.2.30. Choose and document the intended Django version before creating a replacement environment.
- The student migration history has had local edits and deletions. Review `git status` and resolve the migration history before relying on a clean database migration. Do not delete or rewrite migrations to make a reset appear successful.
- `settings.py` currently contains credentials and a Django secret key. Do not commit real secrets; move them to environment variables and rotate any credential that has been exposed.

## Create or activate the virtual environment

From the project root on macOS:

```bash
source venv/bin/activate
python --version
python -m django --version
```

Before installing dependencies into a new environment, confirm the intended Django version. The repository requirements currently install Django 5.2.9:

```bash
python -m pip install -r requirements.txt
```

The `multiselectfield` import comes from the `django-multiselectfield` package listed in that file. After dependency installation and migration review, run:

```bash
python manage.py check
python manage.py showmigrations
python manage.py makemigrations --check --dry-run
```

## Database backup and reset

Stop the development server and any process connected to SQLite before copying or replacing the database. Confirm `DATABASES['default']['NAME']` in `ojt_tracker/settings.py` before touching a database file.

Once the migration history is clean and dependencies load successfully, a backup can be made and checked before a reset:

```bash
cp -p db.sqlite3 "db.sqlite3.backup-$(date +%Y%m%d-%H%M%S)"
shasum -a 256 db.sqlite3 db.sqlite3.backup-*
```

Check that the source and new backup hashes match. Then, only if the existing data is meant to be discarded, remove the local database and apply migrations:

```bash
rm db.sqlite3
python manage.py migrate
```

Keep backups outside version control. The `.gitignore` excludes the local SQLite database, its sidecar files, and backup files.

## Create an administrator

After migrations succeed, create a Django admin account with the custom role set:

```bash
python manage.py shell -c "from accounts.models import User; User.objects.create_superuser(username='admin_test', email='admin_test@example.test', password='replace-this-local-password', role='admin')"
```

The custom `accounts.User` model requires a `role`; the standard interactive command may not ask for it. Replace the example password with a local-only password. Create the other test users with their actual roles (`student`, `instructor`, or `company`) only after reviewing the current models.

## Run the application

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/`; Django Admin is at `http://127.0.0.1:8000/admin/`. The role dashboards use `/student/`, `/instructor/`, `/supervisor/`, and `/admin-dashboard/`.

## Test accounts and sample data

Create test users only after checking current model fields, role restrictions, and required relationships. Useful starter records may include a student, instructor, company supervisor, a `teacher.Class`, an `OJTPlacement` linked to the student and company user, `OJTProgress` records, and a visible `Announcement`. The company name is currently stored on `OJTPlacement`; there is no separate company model in `companies/models.py`.

Use local-only passwords and do not reuse real credentials. Verify each account's password and `role`, then run `python manage.py check` after seeding data.
