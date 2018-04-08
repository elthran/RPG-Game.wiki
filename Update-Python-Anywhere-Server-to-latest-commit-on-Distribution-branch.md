To update the game on our server you need to follow a few steps:
1. Log into [PythonAnywhere.com](https://www.pythonanywhere.com/login/).
2. Follow [Database Migration instructions](https://github.com/elthran/RPG-Game/wiki/Database-migration-instructions) if you want to keep the current user data (_recommended_). If you didn't just come from there ... :)
3. Open a Bash Console on pythonanywhere.com
4. $ `cd rpg_game` to the game folder (should show which branch of GitHub it's connected to)
5. $ `git fetch && git pull` to load the latest version (head) of the distribution branch.
6. Go to [PythonAnyWhere -> Web tab](https://www.pythonanywhere.com/user/elthran/webapps/#tab_id_elthran_pythonanywhere_com) and click on the **Reload elthran.pythonanywhere.com** button.
7. Inevitably ... debug the errors found in https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.error.log and https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.access.log and https://www.pythonanywhere.com/user/elthran/files/var/log/elthran.pythonanywhere.com.server.log. I can't remember which is the important one. I'll try and remember to update this when I do.
8. Commit and push your fixes back to the distribution branch for reintegration into the master branch.