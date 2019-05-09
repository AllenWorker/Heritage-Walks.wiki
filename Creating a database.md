## Creating a Database and database user 
### Creating the database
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
3. The following steps will enable the user to be able to access and modify a singular database:
	
		1. Select the Add Object button in the User Manager
		2. On the new dialog box, select the database you want the user to be able to access/modify.
		3. Once the database has been selected, click `OK`
		4. Next, now back on the User Manager window, check the checkbox next to the database object you just added.
		5. You have now provided the user with the ability to access and modify the selected database.
		6. Click the save button
		
4. The following steps allow a given user to access all databases within your current database manager (not recommended):
    	
    	1. Check the checkbox next to the Global Privileges option in the User Manager
    	2. Click the Save button
5. If you only require the user to be able to read the data from the database (not required for this software):

        1. Follow steps 1 to 3 from the access and modify a singular database instructions.
        2. Then, once back on the User Manager window, open the dropdown next to the database name that you have just added.
        3. In the list that appears, check the box next to the SELECT option.
        4. Click the Save button
