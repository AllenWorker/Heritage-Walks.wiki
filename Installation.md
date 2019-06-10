# Installation

**_These installation instructions assume you are on Windows and using Laragon to setup the Admin Portal! This also assumes that you are installing this software from scratch with no prior version installed._**

## Installing Laragon
1. Go to the Laragon download page [here](https://laragon.org/download/) and download the full version.
2. Once downloaded, run the exe file and install Laragon on to your PC.
3. Go through the installer and ensure that it installs correctly.
	* If you are installing Laragon on a work or school computer, you will find that a few errors will arise.
	Ignore these as they will not cause any issue once the install is finished.
5. Once the install finishes, Laragon should start.

## Installing and Setting Up the Admin Portal
1. Download the admin portal and extract it to the directory you would like to run it from.
2. Open Laragon and press the `Run` button, if the services are not already running.
3. Next, open the Terminal and HeidiSQL by clicking the `Database` and `Terminal` buttons.
4. With the database manager (HeidiSQL) opened, log in using the root user and create a new database (detailed instructions [here](https://github.com/AllenWorker/Heritage-Walks/wiki/Creating-a-database)).
5. Now, still in the database manager, create a new user and give it permissions to allow it to access and modify the database you have just created (detailed instructions [here](https://github.com/AllenWorker/Heritage-Walks/wiki/Creating-a-database)).
6. Next, click into the Terminal window and change into the Heritage Walks directory that you set up earlier.
    * If the directory isn't on your primary drive (C:), type in the drive's designated letter first. For example, `D:`
    * Example Command: cd C:/Users/1/Documents/project/Heritage-Walks
7. Now that you are inside the admin portal directory run the following commands.
    * This command will install all of the packages required to run the admin portal: `composer install`
    * This command will generate a new application key. If this command is not run, the admin portal will not be accessible after it is run: `php artisan key:generate`
8. You now need to locate the .env.example file within the Terminal or Windows Explorer (or other equivalent) and make a copy of it. Rename it to .env
    * If Windows says `You must type a file name`, then add a period (.) to the end of the name so it looks as follows: `.env.`. This will actually rename the file as necessary. Windows will also come up with another additional error, just bypass it by clicking `OK`
9. Now open the new `.env` file within a text editor or code editor (examples include: Notepad++, PHPStorm, or even WordPad) and modify the following values to match the name of the database and user you created earlier:
    * `DB_DATABASE` = Database Name
    * `DB_USERNAME` = Name of User
    * `DB_PASSWORD` = Password of User
10. Save the newly modified file.
11. Now return to the Terminal, and enter `php artisan refresh --seed`, this should place some test data into the database for the program to read from. 
12. Next, enter `php artisan serve`. This should start the program, and connect it to the database.
13. Open a web browser (Internet Explorer not supported at this time), and enter the following into the address bar: [`http://127.0.0.1:8000/`](http://127.0.0.1:8000/)  
14. You should now see the admin portal, log in page.
15. You can now log in using the default username and password, `Administrator` and `Password!` <br>In order to modify these you will have to modify a couple of lines of code for the time being as we don't currently have an interface to change them.


## Terminal Commands
* Change Directory = cd

## Known Issues
* Currently there is a registration page to allow for the creation of a user.
 This will be removed once the admin portal enters final release, as it would allow anyone to access and modify the database.
 
## Troubleshooting
* If you get an Nginx error when starting Laragon that states that port 80 is being blocked by a system process, then you will need to go into the Laragon settings by clicking the settings button in the top right hand corner of the Laragon window, click on the `Service and Ports` tab and 
 change the Nginx port number within there to a different value.
 The commonly used value other than 80 is 81.
