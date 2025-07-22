## Managing Database Migrations

Django automates changes to the database schema with migrations.

If your development changes any application models, be sure to make and commit migrations along with those changes. To create and apply migrations open a separate terminal and run the following commands:

```sh
docker compose exec -it app bash
cd /vim-app
python manage.py makemigrations
python manage.py migrate
```

Commit the resulting migrations files with the model changes.

If changes you make require migrations, or you merge migrations made by others into you development branch, you will need to apply those migrations to your local copy of the database:

```sh
docker compose exec -it app bash
cd /vim-app
python manage.py migrate
```

## Loading Data

At present, UMIL supports an initial list of 262 instruments curated from Wikidata, and their names in English and French. These instruments can be found in `web-app/django/startup_data/umil_instruments_15July_2025.csv`.

Two django management commands are provided to load these initial instruments. These should be run from within the app Docker container by going into its shell.

```sh
docker compose exec -it app bash
cd /vim-app
python manage.py import_languages
python manage.py import_instruments
```

## Indexing Instrument Data to Solr

To index the instrument data to Solr for search, use the `index_data` management command:

```sh
python manage.py index_data
```

This will generate and send a structured list of instruments to Solr. The Hornbostel-Sachs category labels are stored in English only, and translation for other languages (if needed) can be handled on the frontend using Google Translate.