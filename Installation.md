# Installation

### Installing Laragon
1. Go to the Laragon download page [here](https://laragon.org/download/) and download the full version.
2. Once downloaded run the exe file and install Laragon on to your PC.
3. Go through the installer and ensure that it installs correctly.
	* If you are installing Laragon on a work or school computer, you will find that a few errors will arise.
	Ignore these as they will not cause any issue once the install is finished.
5. Once the install finishes, Laragon should start.

### Creating a Database 
Once Laragon has loaded, you should arrive at the following screen:

![Laragon Frontend](images/laragon_front.png "Laragon Frontend")

1. Click the Database button on Laragon's front screen (pictured above)
2. The following dialog will appear:
<br><br>
![Heidi SQL Login](images/heidi_sql_session_manager_login.png "HeidiSQL Login")
<br><br>
3. Using the above dialog box, log in to the database manager.
	* You can use either the root user or another user if you have already created one previously.
4. Once logged in you will see the following dialog box:
<br><br>
![Heidi SQL Frontend](images/heidi_sql_front.png "HeidiSQL Frontend")
<br><br>
5. Create a new database by right clicking on the `Laragon` listing on the left-hand side of HeidiSQL and select the Database option under the `Create new` submenu.
![Heidi SQL - Create New Database](images/heidi_sql_create_new_database.png "HeidiSQL - Create New Database")
<br><br>
6. On the dialog box that comes up input the name you want to give the database.
   Once complete, click the OK button
7. You now have an empty database ready to setup the admin portal.

### Setting up a new user
1. Click on the `Manage user authentication and prvilages` button as pictured below.
![HeidiSQL User Management Button](images/heidi_sql_user_management_button.png "HeidiSQL User Management Button")
2. Next, click on the `Add` button at the top of the user manager window (once again pictured below).
![HeidiSQL User Manager Add Button](images/heidi_sql_user_management_add_button.png "HeidiSQL User Manager Add Button")
3. Once you have clicked the `Add` button, this will populate the window with a new user in the list.
you can then input a username and password, and click the Save button located at the bottom of the window.
<br>![HeidiSQL User Manager Newly Added User](images/heidi_sql_user_management_newly_added_user.png "HeidiSQL User Manager Newly Added User")
4. You have now successfully created a new user, however the user is useless as it doesn't have any permissions.

#### Setting user permissions
1. In the User Manager, used to setup the new user in the previous section, select the user who's permissions you want to add/alter.
2. You now have two options: provide the user with the ability to modify all databases within HeidiSQL (not recommended) or allow the user to edit a single database within HeidiSQL.
3. The following steps will teach you how to setup a new user to access a singular database
	* Create, Read, Update & Delete
		1. Select the Add Object button in the User Manager
		2. Test
2. If you wish to give the user the permission to do anything to the databases just select the global perivileges then 
   press save. 
3. if you wish for the user to just have a read permission to everything, select the down arrow and select read then press 
   save.
4. if the user just needs a certain database, press add object then select what database to access. Then follow either 
   step 2 or 3 to set certain permission to the certain database.

### Install and setup admin portal
1. Once you open up laragon press the run button.
2. Press the follow buttons: 
      *  Database
      *  Terminal
3. In the Database, create a new database by right clicking the word laragon on the left column.
   Press > Create New > Database. Make sure to give your database a name before pressing the ok button.
4. Open up the Terminal now and cd to the the heritage walks file where ever you have downloaded the file.
     *  example cd C:/Users/1/Documents/project/Heritage-Walks
5. Once you have cd into the project now do this command. `composer install` This will install the required code to run 
   this application
6. open the project in a code editor program like examples: notepad++ or php storm. You will see a file called 
   .env.example. Open this file and there should be something like:
	* `DB_CONNECTION=mysql`
	* `DB_HOST=127.0.0.1`
    * `DB_PORT=3306`
    * `DB_DATABASE=homestead`
    * `DB_USERNAME=homestead`
    * `DB_PASSWORD=password`
	
7. Change the following:
       *   DB_DATABASE to the database name you have created, 
       *   DB_USERNAME to either root or if you have created a user ,that name,
       *   DB_PASSWORD to the root password or the user's password. If it's nothing leave it blank.
    * If you wish to have a user instead of using the root. look at how to install laragon page to get information on how 
      to add a user to laragon. 
8. Save the file as .env in the same file this may not work so copy and paste the file then rename it. (if it still 
   doesn't work please make an issue of this) 
9. now enter back into the terminal and enter `php artisan serve ` this should run the program.  should appear with this 
 address to then copy and paste to a web browser to view the program `http://127.0.0.1:8000/`
 
### Troubleshooting
If you get an nginx error about blocked port 80 being blocked by a system process, then you will
need to change the port number.
Click on the cog icon which will lead you to setting. Click on the `services and ports` tab and change the port number.
eg. to 81.