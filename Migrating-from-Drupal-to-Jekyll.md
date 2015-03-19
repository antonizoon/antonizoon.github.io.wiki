One of the predecessor archival organizations, the [Yotsuba Society](http://www.yotsubasociety.org), found that they were getting spam sites injected into their aging Drupal 7.x installation. (yes, if you fail to update, security is like swiss cheese)

Their original plan was simply to shut down the site, but that would have meant the total death of the Yotsuba Society. See, even the archivists have to archived. 

So I instead recommended that they abandon the CMS system entirely. The CMS is often a necessary evil in large, account-based websites which implement forums, rich content, multiple posters, and such. However, by now the Yotsuba Society had significantly reduced it's operations, and was only using the CMS as a blog. Because Drupal 7 was now legacy code, it was starting to get spam ads injected into it to trick some poor saps.

This is a prime example that not everything has to be a giant Wordpress/Drupal/Joomla site. If you're only pushing information in a blog and some pages, perhaps with a few Disqus comments on the side, all you need is a static HTML engine, such as [Jekyll](http://jekyllrb.com/).

* **No more complex interfaces to wrestle with.** Just write a page and push (via FTP or Git).
* **No more bloated WYSIYWG editors.** Just write in Markdown syntax, it's easy to learn and has massive potential. Dump YouTube embed codes in, dump internal image links, and be done with it.
* **No more security issues.** Bloated CMS systems, with their accounts and SQL injection vulnerabilities, offer a massive attack surface, especially if it's not well updated. With Static HTML, there's nothing for attackers to attack, other than the web server admin console.
* **Static HTML uses significantly fewer resources.** You don't need a PHP engine or SQL Database to generate pages on the fly anymore. The HTML pages are pregenerated on the author's computer, and just thrown at the viewer. In fact, you can serve them for free via Github Pages (which allows you to use your same ol' custom domains).

And yes, Static HTML engines support comments too, via [Disqus.](https://help.disqus.com/customer/portal/articles/472138-jekyll-installation-instructions)

## Importing a Drupal Website into Jekyll

Jekyll provides a fully-functional [blog import system](http://import.jekyllrb.com/docs/home/) that will grab all pages, tags, categories from Drupal, by communicating with the SQL server.

1. Install Ruby: [Mac OS X](https://gorails.com/setup/osx/10.10-yosemite) - [Linux](https://www.ruby-lang.org/en/documentation/installation/)
2. Install Node.js: [Mac OS X](http://nodejs.org/download/) - [Linux](https://github.com/joyent/node/wiki/installing-node.js-via-package-manager)
2. Open a command line.
3. [Install Jekyll-Import.](http://import.jekyllrb.com/docs/installation/) Some manual installation may be necessary.
  * NOTE: This converter requires Sequel and the MySQL gems. 
  * MySQL has been superseded by MariaDB in Linux. Make sure to install `mariadb` and `libmariadbclient-dev` (for Debian)
  * The MySQL gem can be difficult to install on OS X. Make sure to install MySQL, and use this argument instead: `--with-mysql-config=/usr/local/mysql/bin/mysql_config`

```
$ sudo gem install sequel
$ sudo gem install execjs
$ sudo gem install mysql --with-mysql-config=/usr/bin/mysql_config
```

4. Use the import commands shown on Jekyll-Import documentation: [Drupal 6](http://import.jekyllrb.com/docs/drupal6/) - [Drupal 7](http://import.jekyllrb.com/docs/drupal7/)

You should edit the fields in the command before using it.

* `dbname` - The name of your database, just as Drupal asked you during installation. (check PHPMyAdmin)
* `user` - The username of the database user. Check your hosting provider's admin console.
* `password` - The password of the database user.
* `host` - The SQL Server hosting all the website data.
* `prefix` - The table prefixes used in the database. Usually, it's `drupal_`, but you might have set something different.

There are two ways to work with the Drupal SQL Database:

1. You can communicate directly with the curren website's Drupal SQL Database. However, it might be necessary to add your current IP as a trusted host (see your hosting provider for more details).
2. Alternatively, you can make a SQL database dump using PHPMyAdmin, import it, and host your own database on your computer. The `host` entry should then be `localhost`. This can be a bit more challenging to set up, but it reduces security vulnerabilities, and is necessary when a backup is all you've got.

For example, here is the command we used to communicate with the Yotsuba Society MySQL Database:

```bash
$ ruby -rubygems -e 'require "jekyll-import";
    JekyllImport::Importers::Drupal7.run({
      "dbname"   => "yotsubasociety",
      "user"     => "yotsubasociety",
      "password" => "put_your_password_here",
      "host"     => "mysql.yotsubasociety.org",
      "prefix"   => "drupal_"
    })'
```

### Set up a SQL Backup and Export from it

Sometimes you might only have access to a SQL database backup. To export this database, you will have to create a local MySQL/MariaDB server, and import the database backup.

1. Install MySQL/MariaDB. Some Linux distros may have already migrated to MariaDB, which is a drop-in replacement for MySQL.
2. Start the MySQLd Service. On Debian/Ubuntu:

    sudo service start mysqld

3. Run the MySQL/MariaDB Secure Installation Script as root, and follow the instructions. Make sure to drop the test database and reload the privilege tables.

    sudo mysql_secure_installation

4. Once you're finished, log in as the root MySQL user.

    mysql -u root -p

5. Create a user to manage the databases. For example, I used user: `localuser` with password: `password`.

```
MariaDB [(none)]> CREATE USER 'localuser'@'localhost' IDENTIFIED BY 'password';
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> GRANT ALL PRIVILEGES ON *.* TO 'localuser'@'localhost'
    ->            WITH GRANT OPTION;
Query OK, 0 rows affected (0.00 sec)

```

6. Now create a new database to import the backup into. In this example, we call it `yotsubasociety`. Then quit.

```
MariaDB [(none)]> create database yotsubasociety;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> quit
```

Now you can import the database. As the `localuser` user, we access the `localhost` SQL server and insert the backup.sql dump into the `yotsubasociety` database.

    mysql -u localuser -p -h localhost yotsubasociety < yotsubasociety352015.sql

Finally, here's the command we used to export to Jekyll from the `localhost` SQL Server. Usually, the prefix is `drupal_`.

```bash
$ ruby -rubygems -e 'require "jekyll-import";
    JekyllImport::Importers::Drupal7.run({
      "dbname"   => "yotsubasociety",
      "user"     => "localuser",
      "password" => "password",
      "host"     => "localhost",
      "prefix"   => "drupal_"
    })'
```

### Cleaning up the Posts

Unfortunately, [due to bugs in the Drupal import script:](https://github.com/jekyll/jekyll-import/issues/90)

* The author names aren't imported.
* The correct slugs aren't imported. In order to maintain compatibility with the old site's links, we need to grab the `url_alias` table as shown in [the Drupal 7 database schema.](https://www.drupal.org/files/er_db_schema_drupal_7.png) 
* The title is corrupted, as shown below:

```
---
layout: post
title: !binary |-
  SW50cm9kdWN0aW9uIHRvIFlvdHN1YmEgU29jaWV0eQ==
created: 1300717398
---
```

On the other hand, the correct title (well, lost underscores and Capitals) is always posted in the filename:

`2014-03-04-the-complete-history-of-4chan.md`

There must be some way we can make the title work. (though maybe it might actually display when compiled?)

### Patching Jekyll-Import to work with Drupal 7

Jekyll-Import's Drupal 7 import scripts just aren't perfect or complete, [as this bug report shows.](https://github.com/jekyll/jekyll-import/issues/90) We had to patch it to give us the `url_alias` and the correct title.

* `title` - We modified this entry from `.to_s` to actually convert the binary junk data into real Unicode strings. 
* `permalink` - A new YAML field that stores the original URL alias from Drupal, to make sure our original links still work. 

```
# Get the relevant fields as a hash, delete empty fields and convert
# to YAML for the header
data = {
	'layout' => 'post',
	'title' => '' + title,
	'permalink' => '/' + title.strip.gsub!(' ', '_'),
	'created' => created,
	'excerpt' => summary
}.delete_if { |k,v| v.nil? || v == ''}.to_yaml
```

### Hacking the Jekyll-Import Gem

We'll have to hack the [Jekyll-Import](https://github.com/jekyll/jekyll-import/blob/master/lib/jekyll-import/importers/drupal7.rb#L76) script to make the title work again. First, we will have to be able to edit the gem, which is non-trivial. Thankfully, this user on StackOverflow has a handy [Fork and Source method.](http://stackoverflow.com/a/8690945)

1. Fork the [Jekyll-Import](https://github.com/jekyll/jekyll-import/) script to your own Github account.
2. Make your edits to [the Drupal import script](https://github.com/antonizoon/jekyll-import/blob/master/lib/jekyll-import/importers/drupal7.rb#L76) on your own repository. For example, I edited the following to add a `permalink` entry with spaces as underscores, and a better Title section:

          # Get the relevant fields as a hash, delete empty fields and convert
          # to YAML for the header
          data = {
            'layout' => 'post',
            'title' => '' + title,
            'permalink' => '/' + title.strip.gsub!(' ', '_'),
            'created' => created,
            'excerpt' => summary
          }.delete_if { |k,v| v.nil? || v == ''}.to_yaml

3. Now, clone your [forked Jekyll-Import repository](https://github.com/antonizoon/jekyll-import/) and add this to the Gemfile (also remove the `gemspec` line):

       gem 'gem_name', :git => 'git://github.com/username/foo'

4. Run the command `bundle install` to install the modified Gem.
5. Run the Jekyll-Import command you planned to use as usual. If it works, submit a pull request to the authors.

(though for me, the changes didn't stick, so I just hacked the file directly at: `/usr/lib/ruby/gems/1.9.1/gems/jekyll-import-0.5.3/lib/jekyll-import/importers/drupal7.rb`)

### Title Cleanup

Although many more of the titles were now displayed correctly, there were still a few inexplicably broken ones in the collection. At least it was easier to  