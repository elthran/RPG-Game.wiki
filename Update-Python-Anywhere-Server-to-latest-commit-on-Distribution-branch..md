To update the game on our server you need to follow a few steps:
1. Log into pythonanywhere.com
2. Follow [Database Migration instructions](https://github.com/elthran/RPG-Game/wiki/Database-migration-instructions) if you want to keep the current user data (_recommended_).
3. Open a Bash Console on pythonanywhere.com
4. $ `cd` to the game folder (should show which branch of GitHub it's connected to)
5. $ `git fetch && git pull` to load the latest version (heat) of the distribution branch.
6. Go to [PythonAnyWhere -> Web tab](https://www.pythonanywhere.com/user/elthran/webapps/#tab_id_elthran_pythonanywhere_com) and click on the **Reload elthran.pythonanywhere.com** button.