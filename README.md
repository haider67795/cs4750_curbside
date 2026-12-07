# Curbside

CS 4750 final project. Curbside is a food truck and restaurant directory built with Flask on a MySQL database.

**Live app:** <https://curbside-626638933293.us-east4.run.app/>

**Team:** Haider Qureshi (xvg3cj), Thieron Cook (egw3dw), Talaal Maxood (fcp3gj), Matthew Vu (qjy4pm)

## What's in this repo

| Path | Contents |
|---|---|
| `final_report.pdf` | Final report (`final_report.qmd` is the Quarto source; images are in `media/`) |
| `curbside/` | Flask app: Python, templates, static files, `requirements.txt`, Cloud Run `Procfile` |
| `curbside/app_permissions.sql` | Grants for `curbside_app`, the database account the app uses |
| `curbside/dev_permissions.sql` | Role and grants for the shared developer account |
| `sql/create_tables.sql` | The 16 tables, with keys and CHECK constraints |
| `sql/triggers.sql` | The 7 triggers |
| `sql/restaurants_dump.sql` | Full `mysqldump` of the database: tables, triggers and data |
| `sql/time_zones.sql` | MySQL time zone data for the zones the app offers, for a local server |

## Recreating the project

### 1. Database

You need MySQL 8. As an administrator account, load the dump. It creates the `restaurants` database with all tables, constraints, triggers and data:

```bash
mysql -u root -p < sql/restaurants_dump.sql
```

To build an empty copy instead, run `sql/create_tables.sql` and then `sql/triggers.sql`.

The app converts stop times with `CONVERT_TZ` and named time zones such as `America/New_York`, which need MySQL's time zone tables. Cloud SQL already has them. A new local server does not, so load the zones the app uses:

```bash
mysql -u root -p < sql/time_zones.sql
```

This file only adds rows when the server has no time zone data, so it is safe to run on any server.

### 2. Database accounts

Create the app account, then run the grants file:

```sql
CREATE USER 'curbside_app'@'%' IDENTIFIED BY 'choose-a-password';
```

```bash
mysql -u root -p < curbside/app_permissions.sql
```

`curbside/dev_permissions.sql` is optional. It creates the limited developer account described in Part 3 of the report.

### 3. Run the app

Follow [curbside/README.md](curbside/README.md) to install the requirements and create `curbside/.env`. For a local MySQL server, set these in `.env`:

```text
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=curbside_app
DB_PASSWORD=choose-a-password
```

Then start Flask from the `curbside` folder:

```bash
python -m flask --app app run --port=8080
```

Open <http://127.0.0.1:8080/>. Create an account to post reviews, and open **My vendors** to create a listing and try the owner tools.

### 4. Deploying

`curbside/README.md` also has the Cloud Run deployment steps that the live app uses.
