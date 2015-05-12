The **4archive**, one of the few selective public archives of 4chan data, shut down on May 7th, 2015.

## Exporting from MySQL Dump

The first step was to convert the MySQL Dump into a manageable offline database. I decided to choose SQLite, since it is a portable and simple SQL Database format. (Later on, I might look into CouchDB or MongoDB due to the workings of our chan.zip format).

I imported the MySQL dump into a local MariaDB server (via Linux, of course). Then, following this export guide, I used the Ruby gem `sequel` to convert to SQLite.

```bash
$ gem install sequel mysql sqlite3 
$ sequel mysql://user:password@host/database -C sqlite://db.sqlite
```

### Importing a MySQL Dump


{% endhighlight %}

### Set up a SQL Backup and Export from it

Sometimes you might only have access to a SQL database backup. To export this database, you will have to create a local MySQL/MariaDB server, and import the database backup.

1. Install MySQL/MariaDB. Some Linux distros may have already migrated to MariaDB, which is a drop-in replacement for MySQL.
2. Start the MySQLd Service. On Debian/Ubuntu:

       sudo service mysqld start

3. Run the MySQL/MariaDB Secure Installation Script as root, and follow the instructions. Make sure to drop the test database and reload the privilege tables.

       sudo mysql_secure_installation

4. Once you're finished, log in as the root MySQL user.

       mysql -u root -p

5. Create a user to manage the databases. For example, I used user: `localuser` with password: `password`.

```mysql
MariaDB [(none)]> CREATE USER 'localuser'@'localhost' IDENTIFIED BY 'password';
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> GRANT ALL PRIVILEGES ON *.* TO 'localuser'@'localhost'
    ->            WITH GRANT OPTION;
Query OK, 0 rows affected (0.00 sec)
```

6. Now create a new database to import the backup into. In this example, we call it `yotsubasociety`. Then quit.

```mysql
MariaDB [(none)]> create database yotsubasociety;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> quit
```

Now you can import the database. As the `localuser` user, we access the `localhost` SQL server and insert the backup.sql dump into the `yotsubasociety` database.

```bash
$ mysql -u localuser -p -h localhost yotsubasociety < yotsubasociety352015.sql
```

## Wgetting all the Imgur/Imageshack Images

The next step is to obtain all the Imgur/Imageshack images. 4archive was unique in that it hosted no images, instead depending on third-party services to do the hard work.

However, it's a good idea to keep these images archived in the Internet Archive, so we need to make a list of images to scrape. Another good idea is to sort them by chan.zip style folders.

## Displaying the Threads

The next step was to export all the threads from this database into chan.zip format, which can then be hosted on Github Pages.

### JSON Templating

This meant that we finally needed to implement the JSON Templating system, using Jinja2 or such.