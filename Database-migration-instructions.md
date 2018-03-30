To migrate the database (if you have old content/new user accounts on the server that you want to retain when pushing a new game version to the server).

1. Log in to [PythonAnywhere](https://www.pythonanywhere.com/login/).
2. Open a [Bash Console](https://www.pythonanywhere.com/user/elthran/consoles/bash/new). Preferable at the top level directory.
3. In shell run `mysqldump -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR 'elthran$rpg_database' -t > mydb_data.sql`
5. Open a bash console in your local _RPG-game_ directory.
6. Run `git checkout -b database_migration ea3d5ed039ed` -> where _ea3d5ed039ed_ is the hash of the latest commit that the server is running on. This should mean that your database structure is compatible.
7. Go to the [list of files](https://www.pythonanywhere.com/user/elthran/files/home/elthran) and download the new **mydb_data.sql** file and save it in your local _RPG-game/static_ directory.
8. Run `python3 clean_start.py -m` -> This should create a blank database to import the MySQL dump into.
9. Run `alembic revision --autogenerate -m "Blank database"` -> This will make a initial revision that imports all the basic metadata into the database.
10. Run `alembic upgrade head`.
11. In shell run `mysql -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR 'rpg_database' < static/mydb_data.sql` -> this should import the data from the Server database into your local database for migration through Alembic.
12. Merge the latest code into this branch `git merge origin/master` or origin/distribution or whatever ...
13. Fix any merge conflicts and push the code.
14. Run `alembic revision --autogenerate -m "Latest Schema"`
15. Modify the newly created "7acbd0f9b122_latest_schema.py" file (RPG-game/alembic/versions/7acbd0f9b122_latest_schema.py) and do the migration of the data manually! NOTE: the number will be random.

> Possibly useful ....
7. Run `mysql -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR -e "DROP DATABASE IF EXISTS rpg_database;"`
8. Run `mysql -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR -e "CREATE DATABASE rpg_database;"`

