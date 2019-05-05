1. `https://laragon.org/download/` Just download the full version of laragon. laragon will lead you to sourceforge to 
    download this program.
2. Once installed press on it to run the installer. 
3. Go through the installer just remember to deselect the virtual server part
4. once finish if you are at an business place with limited permissions to computer don't worry just press cancel. It should 
   still run and install laragon. 
5. The program should appear then you should be able to press start.

## Troubleshooting
If you get an nginx error about blocked port 80 being blocked by a system process, then you will
need to change the port number.
Click on the cog icon which will lead you to setting. Click on the `services and ports` tab and change the port number.
eg. to 81.

## Database login 
On the main page there is a database button which when it's pressed on it will lead you to the session manager which has an password option. After installing laragon the session manager won't have a password to access the database. 
To add an password go back to the main laragon settings and press on the word `menu > MySQL > change root password`. Just make sure that nothing is running, if there is things running press the stop button and try changing the root password again. 

### Create Database Users
To create a database user do the follow steps:
1. press start all then the database button
2. log in as the root and press open to open the database.
3. Once the database is open there is a icon of people on the second top bar. Press that to open the users menu.
4. Just press add to add a user. Then you can enter the fields then press save.

### Set permissions to the User 
1. In the user menu select the user you wish to set permissions to.
2. If you wish to give the user the permission to do anything to the databases just select the global perivileges then 
   press save. 
3. if you wish for the user to just have a read permission to everything, select the down arrow and select read then press 
   save.
4. if the user just needs a certain database, press add object then select what database to access. Then follow either 
   step 2 or 3 to set certain permission to the certain database.
