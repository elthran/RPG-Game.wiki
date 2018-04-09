To migrate the database (if you have old content/new user accounts on the server that you want to retain when pushing a new game version to the server).

1. Log in to [PythonAnywhere](https://www.pythonanywhere.com/login/).
2. Open a [Bash Console](https://www.pythonanywhere.com/user/elthran/consoles/bash/new). Preferable at the top level directory.
3. In shell run `mysqldump -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR 'elthran$rpg_database' -t > mydb_data.sql`
4. Go to the [list of files](https://www.pythonanywhere.com/user/elthran/files/home/elthran) and download the new **mydb_data.sql** file and save it in your local _RPG-game/static_ directory.
5. Open a bash console in your local _RPG-Game_ directory.
6. Run `git checkout -b database_migration origin/distribution` -> where distribution branch is running on the same commit as the server (commit _5913cbb4bdccb9ea36c71cadc61a18e60e5b4f07_). This should mean that your database structure is compatible.
7. Then run `git push --set-upstream origin database_migration`. Or database_migration will _be_ distribution.
> Using 2 databases during migrations. **old_rpg_database** (database with old style schema), **rpg_database** (database with new style schema, created via `python3 clean_start.py -f`)
8. Run `python3 clean_start.py -m` -> This should create a database called _old_rpg_database_ that is blank and has the current (old style) schema to import the MySQL dump into.
9. In shell run `mysql -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR 'old_rpg_database' < static/mydb_data.sql` -> this should import the data from the Server database into your local database for migration.
10. Merge the latest code into this branch `git merge origin/master`
11. Fix any merge conflicts and push the code (note: the current schema should now be the new style schema).
12. Run `python3 clean_start -f` and quit when the database is fully loaded (ctrl+c). This will create a new database _rpg_database_ with the current (new style) schema.
13. 1. **Optional** Modify the alembic.ini file. Set `sqlalchemy.url = mysql+mysqldb://elthran:7ArQMuTUSoxXqEfzYfUR@localhost/old_rpg_database`
    1. **Optional** Run `alembic revision --autogenerate -m "Latest Schema"` ... and use the newly created file in RPG-Game/alembic/versions file to help you create the data_migration file ...
14. Write a data migration script in migrations/ folder called data_migration_v1 (or whatever migration version you are on). There should be some helper functions in the folder and other examples of migration scripts as well.
15. Run `python3 migrations/data_migration_v1.py` (or whatever migration version we are on). **NOTE**: you can use `python3 clean_start.py -f` while debugging your migration script as it will only reset the new style database while leaving the old one unchanged.

> Considering dumping full database schema as well as data .. this might prevent conflicts with prebuilt_objects.py
16. Dump the database. Run `mysqldump -u elthran -h localhost -p7ArQMuTUSoxXqEfzYfUR 'rpg_database' > static/mydb_new_database.sql`. (dumps data and schema)
17. Upload this file to the [server](https://www.pythonanywhere.com/user/elthran/files/home/elthran).
18. [Migrate the code on the server to the latest version](https://github.com/elthran/RPG-Game/wiki/Update-Python-Anywhere-Server-to-latest-commit-on-Distribution-branch)
19. Next delete and recreate the database. Run `mysql -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR`. 
20. Then in the mysql> prompt run `DROP DATABASE IF EXISTS elthran$rpg_database;`
21. Then do `CREATE DATABASE elthran$rpg_database;`. And then type `exit`. You should be back at the bash prompt $ now.
21. Finally import the migrated database into the server database via `mysql -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR 'elthran$rpg_database' < mydb_new_database.sql`
22. Reload the web app (if you have migrated the code base as well).
> Take a long break.



### More failed options ...
14. Run `alembic revision --autogenerate -m "Latest Schema"` - **!important! do NOT run `alembic upgrade head`.**
15. Modify the newly created "7acbd0f9b122_latest_schema.py" file (RPG-game/alembic/versions/7acbd0f9b122_latest_schema.py) and do the migration of the data manually! NOTE: the number will be random.

> You should begin the data migration after creating all new columns but before dropping any. This will require moving some of the _add_column_'s up above the _drop_column_'s. Leave the _create_foreign_key_'s alone for now.
And example of a data migration is:
```python
def upgrade():
    ## Autogen schema migration with no drop's e.g. 
    
    # Some add columns that I moved up the migration.
    op.add_column('ability', sa.Column('_current', sa.String(length=50), nullable=True))
    op.add_column('ability', sa.Column('_next', sa.String(length=50), nullable=True))
    op.add_column('ability', sa.Column('hero_id', sa.Integer(), nullable=True))

    # Start of data migration
    # using the session.
    # using the session.
    meta = sa.MetaData(bind=op.get_bind())
    meta.reflect()

    Session = sa.orm.sessionmaker()
    session = Session(bind=op.get_bind())

    abilities_table = meta.tables['abilities']
    ability_table = meta.tables['ability']

    AbilitiesTemp = type("AbilitiesTemp", (), {})
    sa.orm.mapper(AbilitiesTemp, abilities_table)
    Temp = type('Temp', (object,), {})
    sa.orm.mapper(Temp, ability_table)

    ability_query = session.query(ability_table).all()

    for obj in ability_query:
        abilities_id = getattr(obj, "abilities_id")
        if abilities_id:
            abilities_obj = session.query(AbilitiesTemp).get(abilities_id)  # Allows get with temp object.
            obj = session.query(Temp).get(obj.id)  # get modifiable version of object.
            setattr(obj, 'hero_id', abilities_obj.hero_id)
            # print(abilities_id, abilities_obj.id, abilities_obj.hero_id, obj.hero_id)
            session.commit()

    ## The autogenerated schema data with drop's in it.
```



> Possibly useful ....

9. Run `alembic revision --autogenerate -m "Blank database"` -> This will make a initial revision that imports all the basic metadata into the database.
10. Run `alembic upgrade head`. -> If this doesn't work add in:

```python
def upgrade():
    engine = op.get_bind()
    engine.execute("SET FOREIGN_KEY_CHECKS=0;")
    ## The autogenerated code
    engine.execute("SET FOREIGN_KEY_CHECKS=1;")
```


