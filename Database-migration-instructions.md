To migrate the database (if you have old content/new user accounts on the server that you want to retain when pushing a new game version to the server).

1. Log in to [PythonAnywhere](https://www.pythonanywhere.com/login/).
2. Open a [Bash Console](https://www.pythonanywhere.com/user/elthran/consoles/bash/new). Preferable at the top level directory.
3. In shell run `mysqldump -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR 'elthran$rpg_database' -t > mydb_data.sql`
4. Go to the [list of files](https://www.pythonanywhere.com/user/elthran/files/home/elthran) and download the new **mydb_data.sql** file and save it in your local _RPG-game/static_ directory.
>....... This didn't work. Trying new way using alembic and reverting to an older commit.

5. Open a bash console in your local _RPG-game_ directory.
6. Run `git checkout -b database_migration ea3d5ed039ed` -> where _ea3d5ed039ed_ is the hash of the latest commit that the server is running on. This should mean that your database structure is compatible.

> Attempting to come up with new process ..... 
6. In shell run `mysql -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR 'rpg_database' < static/mydb_data.sql`
7. This will throw a tonne of errors. (see image I haven't added yet).
8. Delete all rows in the **mydb_data.sql** file that have an error similar to:
> ERROR 1146 (42S02) at line 298: Table 'rpg_database.specialization_container' doesn't exist
This is because we have probably deleted refactored out a bunch of database tables :P. Remember to save the file.
9. In shell run `mysql -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR 'rpg_database' -i < mydb_data.sql`
