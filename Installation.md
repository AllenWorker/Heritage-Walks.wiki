#[Back](https://github.com/AllenWorker/Heritage-Walks/wiki/Home)



###Installing Laragon

1. Go to the Laragon download page [here](https://laragon.org/download/) and download the full version.
2. Once downloaded run the exe file and install Laragon on to your PC.
3. Go through the installer and ensure that it installs correctly.
	* If you are installing Laragon on a work/school computer, you will find that a few errors will arise.
	Ignore these as they will not cause any issue once the install is finished.
5. Once the install finishes, Laragon should start.

### Creating a Database 
Once Laragon has loaded, you should arrive at the following screen:
![Laragon Frontend](images/laragon_front.png)

To create a database:

1. Click the Database button on Laragon's front screen (pictured above)
2. dffgdgd

On the main page there is a database button which when it's pressed on it will lead you to the session manager which has an password option. After installing laragon the session manager won't have a password to access the database. 
To add an password go back to the main laragon settings and press on the word `menu > MySQL > change root password`. Just make sure that nothing is running, if there is things running press the stop button and try changing the root password again. 

#### Create Database Users
To create a database user do the follow steps:
1. press start all then the database button
2. log in as the root and press open to open the database.
3. Once the database is open there is a icon of people on the second top bar. Press that to open the users menu.
4. Just press add to add a user. Then you can enter the fields then press save.

#### Set permissions to the User 
1. In the user menu select the user you wish to set permissions to.
2. If you wish to give the user the permission to do anything to the databases just select the global perivileges then 
   press save. 
3. if you wish for the user to just have a read permission to everything, select the down arrow and select read then press 
   save.
4. if the user just needs a certain database, press add object then select what database to access. Then follow either 
   step 2 or 3 to set certain permission to the certain database.

####Install and setup admin portal
1. Once you open up laragon press the run button.
2. Press the follow buttons: 
      *  Database
      *  Terminal
3. In the Database, create a new database by right clicking the word laragon on the left column.
   Press > Create New > Database. Make sure to give your database a name before pressing the ok button.
4. Open up the Terminal now and cd to the the heritage walks file where ever you have downloaded the file.
     *  example cd C:\Users\1\Documents\project\Heritage-Walks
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
 
#### Troubleshooting
If you get an nginx error about blocked port 80 being blocked by a system process, then you will
need to change the port number.
Click on the cog icon which will lead you to setting. Click on the `services and ports` tab and change the port number.
eg. to 81.