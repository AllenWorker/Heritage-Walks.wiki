## Heritage Walks Project Part 1
Heritage walks Project Part 1 is an admin portal for an mobile application which is part 2 of this project. This portal should be able to add, update and read a database which part 2 will be connected to. Heritage walks will be an application which users use as a tour guide to see where certain locations are and get information on these locations. During the development of part 1 we have been using Laragon to run this on a localhost.     

### How To Run 
If you haven't used laragon before please view the how to install laragon page.
This is how to run the application on laragon:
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
   `DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=homestead
    DB_USERNAME=homestead
    DB_PASSWORD=password`
    * Change the 
       *   DB_DATABASE to the database name you have created, 
       *   DB_USERNAME to either root or if you have created a user ,that name,
       *   DB_PASSWORD to the root password or the user's password. If it's nothing leave it blank.
    * If you wish to have a user instead of using the root. look at how to install laragon page to get information on how 
      to add a user to laragon. 
7. Save the file as .env in the same file this may not work so copy and paste the file then rename it. (if it still 
   doesn't work please make an issue of this) 
8. now enter back into the terminal and enter `php artisan serve ` this should run the program.  should appear with this 
 address to then copy and paste to a web browser to view the program `http://127.0.0.1:8000/`
 
    