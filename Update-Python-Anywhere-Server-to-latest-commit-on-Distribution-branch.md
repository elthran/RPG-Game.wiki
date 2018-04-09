To update the game on our server you need to follow a few steps:
1. Log into [PythonAnywhere.com](https://www.pythonanywhere.com/login/).
2. Follow [Database Migration instructions](https://github.com/elthran/RPG-Game/wiki/Database-migration-instructions) if you want to keep the current user data (_recommended_). If you didn't just come from there ... :)
3. Open a Bash Console on pythonanywhere.com
4. $ `cd rpg_game` to the game folder (should show which branch of GitHub it's connected to)
5. Run `git stash`. To stash the custom server database url and app.secret_key.
6. $ `git fetch && git pull` to load the latest version (head) of the distribution branch.
7. Run `git stash pop`. To recover the custom server database url and app.secret_key.
> **Ignore steps 8, 9 (the ones about setting the url and secret key) if you used `git stash`.
8. Update [app.py](https://www.pythonanywhere.com/user/elthran/files/home/elthran/rpg_game/app.py?edit) and change the database url to the server one (uncomment/comment the correct line).
9. Update app.py and set the app.secret key (using python generate a random key, do NOT push it to github!)
10. **OPTIONAL** If migrating user data (and you are updating the current schema) run `cd .. ` then `mysql -h elthran.mysql.pythonanywhere-services.com -u elthran -p7ArQMuTUSoxXqEfzYfUR 'elthran$rpg_database' < mydb_new_database.sql`. **Don't do this if you haven't backed up the current user data as it will erase everthing. Irrevocably.**
9. Go to [PythonAnyWhere -> Web tab](https://www.pythonanywhere.com/user/elthran/webapps/#tab_id_elthran_pythonanywhere_com) and click on the **Reload elthran.pythonanywhere.com** button.
10. Inevitably ... debug the errors found in https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.error.log and https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.access.log and https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.server.log. I can't remember which is the important one. I'll try and remember to update this when I do.
11. Commit and push your fixes back to the distribution branch for reintegration into the master branch. **Note: if you commit anything you need to remodify the app.secret key and reload the app.**

### Helpful tips:
Upgrade a package using: `pip3.5 install --user -U jinja2` - the --user installs for the pythonanwhere user (me), -U or --upgrade upgrades the package.