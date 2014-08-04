1. Remove south from settings

1. Remove old south migrations directories

1. Drop south tables in Postgres

1. Update related django packages before upgrading django itself (many of them will re-install Django 1.6)

1. Checkout revision prior to model changes (tagged: refactor-project-panel-baseline) 

    `git checkout refactor-project-panel-baseline`

1. Create initial migration for the django project app:

    `python manage.py makemigrations repository`

1. Apply all initial migrations:

    `python manage.py migrate`

1. Checkout revision after renaming model (tagged: refactor-project-panel-01-rename-model) 

    `git checkout refactor-project-panel-01-rename-model`

1. Create empty migration and add the `RenameModel` operation:

    `python manage.py makemigrations --empty repository`


>     operations = [
>         migrations.RenameModel('ProjectPanel', 'PanelTemplate')
>     ]

1. Apply the migration for the repository app.

    `python manage.py migrate repository`

1. Checkout revision after renaming ProjectPanel related fields (tagged: refactor-project-panel-02-rename-project-panel-fields) 

    `git checkout refactor-project-panel-01-rename-project-panel-fields`

1. Create another empty migration and add the `RenameField` operations for both ProjectPanelParameter and SitePanel.

    `python manage.py makemigrations --empty repository`

>     operations = [
>         migrations.RenameField('ProjectPanelParameter', 'project_panel', 'panel_template'),
>         migrations.RenameField('SitePanel', 'project_panel', 'panel_template')
>     ]