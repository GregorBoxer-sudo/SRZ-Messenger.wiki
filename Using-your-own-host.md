1. A server with MySQL and PHP is needed to use the messenger.
2. To set up the messenger, copy the files into the web directory.
3. Create a database using localhost/PHPMyAdmin. Optionally you can create a restricted user for the messenger 
   (recommended - needs data permissions).
4. Import the table as a SQL file. In PHPMyAdmin, you can select the desired database and select the SQL file in 
   the tab "import". You can find it in the Git folder as chats.sql. 
5. Next, edit the file "dbh.php" in the directory "PHP".
6. You have to enter the name of your newly created database and the desired user's log-in data.

`NOTE: Do not forget to change the hostname. If the database is not on another server, the host will be the "localhost" by default. You can start using the messenger immediately, once you have adjusted everything.`