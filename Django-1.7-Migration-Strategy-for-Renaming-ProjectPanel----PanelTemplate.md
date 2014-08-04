1. Remove south from settings

1. Remove old south migrations directories

1. Drop south tables in Postgres

1. Update related django packages before upgrading django itself (many of them will re-install Django 1.6)

1. Checkout revision prior to model changes (tagged: refactor-project-panel-baseline) 

    `git checkout refactor-project-panel-baseline`

1. Create initial migration for the django project app:

    `python manage.py makemigrations repository`

1. Apply migration:

    `python manage.py migrate`

1. Checkout revision after renaming model (tagged: refactor-project-panel-01-rename-model) 

    `git checkout refactor-project-panel-01-rename-model`

1. Create empty migration and add the `RenameModel` operation:

    `python manage.py makemigrations --empty repository`


>     operations = [
>         migrations.RenameModel('ProjectPanel', 'PanelTemplate')
>     ]

1. Apply the migration.

    `python manage.py migrate`

