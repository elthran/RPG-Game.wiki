### To update the game on our server you need to follow a few steps:
1. Follow [Database Migration instructions](https://github.com/elthran/RPG-Game/wiki/Database-migration-instructions) if you want to keep the current user data (_recommended_). If you didn't just come from there ... :)
2. **After** migrating the Database -> update the _distribution_ branch to the latest version of master via a [Pull Request on GitHub](https://github.com/elthran/RPG-Game/pulls)
3. Log into [PythonAnywhere.com](https://www.pythonanywhere.com/login/).
4. Open a Bash Console on pythonanywhere.com
5. $ `cd rpg_game` to the game folder (should show which branch of GitHub it's connected to)
6. $ `git fetch && git pull` to load the latest version (head) of the distribution branch.
7. $ `export FLASK_APP=elthranonline` - set flask app variable
8. $ `/home/marlen :rpg_game$ pip3 install --user .` - install the new version
> **Option steps (the ones about setting the url and secret key).

> 1. Update private_config.py SERVER_DATABASE_URL if needed [private_config.py](https://www.pythonanywhere.com/user/elthran/files/home/elthran/rpg_game/private_config.py?edit)

> 2. Update private_config.py and set the SECRET_KEY if needed (using python generate a random key, **DO NOT PUSH private_config.py TO GITHUB OR YOU WILL HAVE TO REDO ALL YOUR PRIVATE KEYS!**)
10. Go back to [database migration instructions](https://github.com/elthran/RPG-Game/wiki/Database-migration-instructions)
11. Go to [PythonAnyWhere -> Web tab](https://www.pythonanywhere.com/user/elthran/webapps/#tab_id_elthran_pythonanywhere_com) and click on the **Reload elthran.pythonanywhere.com** button.
12. Inevitably ... debug the errors found in (order of usefulness, new data appears at bottom of files) 
* https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.error.log and 
* https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.access.log and 
* https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.server.log.
13. Commit and push your fixes back to the distribution branch for reintegration into the master branch.

### Helpful tips:
Upgrade a package using: `pip3.5 install --user -U jinja2` - the --user installs for the pythonanwhere user (me), -U or --upgrade upgrades the package.