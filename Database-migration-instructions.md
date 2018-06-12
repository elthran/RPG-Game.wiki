To migrate the database (if you have old content/new user accounts on the server that you want to retain when pushing a new game version to the server).

1. Log in to [PythonAnywhere](https://www.pythonanywhere.com/login/).
2. Open a [Bash Console](https://www.pythonanywhere.com/user/elthran/consoles/bash/new). Preferable at the top level directory.
3. In shell run `mysqldump -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR 'elthran$rpg_database' -t > mydb_data.sql`
4. Go to the [list of files](https://www.pythonanywhere.com/user/elthran/files/home/elthran) and download the new **mydb_data.sql** file and save it in your local _RPG-game_ directory.
5. Open a bash console in your local _RPG-Game_ directory.
6. Run `git checkout -b database_migration origin/distribution` -> where distribution branch is running on the same commit as the server (commit _5913cbb4bdccb9ea36c71cadc61a18e60e5b4f07_). This should mean that your database structure is compatible.
7. Then run `git push --set-upstream origin database_migration`. Or database_migration will _be_ distribution.
> Using 2 databases during migrations. **old_rpg_database** (database with old style schema), **rpg_database** (database with new style schema, created via `python3 clean_start.py -f`)
8. Run `python3 clean_start.py -m` -> This should create a database called _old_rpg_database_ that is blank and has the current (old style) schema to import the MySQL dump into. **NOTE: this command may need to be updated occasionally!**
9. In shell run `mysql -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR 'old_rpg_database' < mydb_data.sql` -> this should import the data from the Server database into your local database for migration.
10. Merge the latest code into this branch `git merge origin/master`
11. Fix any merge conflicts and push the code (note: the current schema should now be the new style schema).
12. Run `python3 clean_start -f`. This will create a new database _rpg_database_ with the current (new style) schema.
13. 1. **Optional** Modify the alembic.ini file. Set `sqlalchemy.url = mysql+mysqldb://elthran:7ArQMuTUSoxXqEfzYfUR@localhost/old_rpg_database`
    1. **Optional** Run `alembic revision --autogenerate -m "Latest Schema"` ... and use the newly created file in RPG-Game/alembic/versions file to help you create the data_migration file ...
14. Write a data migration script in migrations/ folder called data_migration_v4 (or whatever migration version you are on). There should be some helper functions in the folder and other examples of migration scripts as well.
15. Run `python3 migrations/data_migration_v4.py` (or whatever migration version we are on). **NOTE**: you can use `python3 clean_start.py -f` while debugging your migration script as it will only reset the new style database while leaving the old one unchanged.
16. Iteratively push updates to you migration script until you are confident that everything is migrated.

> Dump full database schema as well as data .. this will prevent conflicts with prebuilt_objects.py
17. Dump the local database. Run `mysqldump -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR 'rpg_database' > mydb_new_database.sql`. (dumps data and schema)
18. Upload this file to the [server](https://www.pythonanywhere.com/user/elthran/files/home/elthran).
19. Merge the database_migration code into master branch -> probably via a Pull Request from GitHub. Then _delete_ the database_migration branch.
### Next delete and recreate the database. (on the server).
1. Run `mysql -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR`. 
2. Then in the mysql> prompt run `DROP DATABASE IF EXISTS elthran$rpg_database;`
3. Then do `CREATE DATABASE elthran$rpg_database;`. And then type `exit`. You should be back at the bash prompt $ now.
4. Finally import the migrated database into the server database via `mysql -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR 'elthran$rpg_database' < mydb_new_database.sql`
5. Reload the web app (if you have migrated the code base as well).
> Take a long break.
### Finally
1. [Migrate the code on the server to the latest version](https://github.com/elthran/RPG-Game/wiki/Update-Python-Anywhere-Server-to-latest-commit-on-Distribution-branch)


