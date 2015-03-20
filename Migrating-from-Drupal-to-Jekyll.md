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

Jekyll-Import's Drupal 7 import scripts just aren't perfect or complete, [as this bug report shows.](https://github.com/jekyll/jekyll-import/issues/90) We had to patch it to give us the correct title.

I have fixed this bug entirely by forcing the strings into Unicode format (and stripping any preceding and ending whitespace with `strip`):

```ruby
# Get the relevant fields as a hash, delete empty fields and convert
# to YAML for the header
data = {
	'layout' => 'post',
	'title' => title.strip.force_encoding("UTF-8"),
	'created' => created,
	'excerpt' => summary
}.delete_if { |k,v| v.nil? || v == ''}.to_yaml
```

That way, it works even for those pesky titles with stray \xE2 junk that screws everything up.

### Hacking the Jekyll-Import Gem

Before the change went live at the [Jekyll-Import](https://github.com/jekyll/jekyll-import/blob/master/lib/jekyll-import/importers/drupal7.rb#L76) gem, I had to push the change to my existing gem to make the title work. First, we will have to be able to edit the gem, which is non-trivial. Thankfully, this user on StackOverflow has a handy [Fork and Source method.](http://stackoverflow.com/a/8690945)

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

### Inject url_alias

If your website used a `url_alias`, as it probably should have, you will definitely want to inject them into the blog pages as a Jekyll `permalink`. 

Sadly, [as you see from the Drupal 7 Schema](https://www.drupal.org/files/er_db_schema_drupal_7.png), the `url_alias` table is in no way relationally related to a node, which is just plain stupid and makes life hard.

I guess the only way to insert this right is to do it by hand. That's what we were forced to do.

First, use the following MySQL command to open the table and grab everything from the `url_alias` table.

```
MariaDB [(none)]> USE yotsubasociety
Database changed
MariaDB [yotsubasociety]> SELECT * FROM drupal_url_alias;
```

You will obtain all the `url_alias` from the database:

| pid | source  | alias                                                    | language |
|----:|:-------:|:---------------------------------------------------------|:---------|
|   1 | node/4  | articles                                                 | und      |
|   2 | node/6  | the_otaku_continuum                                      | und      |
|   3 | node/7  | contact                                                  | und      |
|   4 | node/8  | imageboardguide                                          | und      |
|   5 | node/9  | boardsfaq                                                | und      |
|   6 | node/10 | Channerstages                                            | und      |
|   7 | node/5  | staff_recruitment_and_content_drive                      | und      |
|   9 | node/12 | archiveslaunch                                           | und      |
|  10 | node/13 | An_Ode_to_the_F40PH                                      | und      |
|  11 | node/14 | news_update_5_23_2011                                    | und      |
|  12 | node/15 | Critique_and_Commentary                                  | und      |
|  13 | node/16 | What_is_Chanthropology                                   | und      |
|  14 | node/17 | originsofanon_pti                                        | und      |
|  15 | node/18 | originsofanon_ptii                                       | und      |
|  16 | node/19 | originsofanon_ptiii                                      | und      |
|  17 | node/20 | 20084chanthreads                                         | und      |
|  18 | node/21 | yotsuba_archiver_changeover                              | und      |
|  19 | node/22 | the2ndchannel_pti                                        | und      |
|  20 | node/23 | Raids_and_invasions_briefing                             | und      |
|  21 | node/24 | eternal_summer                                           | und      |
|  22 | node/25 | Classic_4chan_memes                                      | und      |
|  23 | node/26 | YS_Staff                                                 | und      |
|  24 | node/27 | Briefings                                                | und      |
|  25 | node/28 | Futaba_Channel_Briefing                                  | und      |
|  26 | node/29 | 2channel_briefing                                        | und      |
|  27 | node/30 | material_submission                                      | und      |
|  28 | node/31 | Join_us                                                  | und      |
|  29 | node/32 | How_to_Easily_Archive_a_Web_Site                         | und      |
|  30 | node/33 | Television_Mostly_Sucks                                  | und      |
|  31 | node/34 | briefing_channers_age                                    | und      |
|  32 | node/35 | YSArchives_Update10_10_2011                              | und      |
|  33 | node/36 | burial_of_Illusion_of_rules_one_and_two                  | und      |
|  34 | node/37 | TheSecondChannel                                         | und      |
|  35 | node/38 | TheThirdChannel                                          | und      |
|  36 | node/39 | news_update-10-30-2011                                   | und      |
|  37 | node/40 | re-savetheinternet                                       | und      |
|  38 | node/41 | like_fish                                                | und      |
|  39 | node/42 | Report_of_Joint_Operations                               | und      |
|  40 | node/43 | 2011_Diaspora                                            | und      |
|  41 | node/44 | americawonet                                             | und      |
|  42 | node/45 | how_to_lurk_moar                                         | und      |
|  43 | node/46 | Alternatives_to_Scared_Straight                          | und      |
|  44 | node/47 | chanverse_racism_briefing                                | und      |
|  45 | node/48 | 1-26-2012_pressrelease                                   | und      |
|  46 | node/49 | dealing_with_depression                                  | und      |
|  47 | node/50 | Can_you_make_a_emblem                                    | und      |
|  48 | node/51 | If_anyone_cares                                          | und      |
|  49 | node/52 | sp_superbowl2012                                         | und      |
|  50 | node/53 | ruoccupy                                                 | und      |
|  51 | node/54 | Nurse-kun_archives                                       | und      |
|  52 | node/55 | facesofanonpti                                           | und      |
|  53 | node/56 | facesofanonptii                                          | und      |
|  54 | node/57 | YSchan_first_year                                        | und      |
|  55 | node/59 | wikichan_restoration_complete                            | und      |
|  56 | node/60 | YSArchives_Update_5_6_2012                               | und      |
|  57 | node/61 | Computer games keep me mentally active                   | und      |
|  58 | node/62 | tuesday is backup day                                    | und      |
|  59 | node/63 | 2012Hibernation                                          | und      |
|  60 | node/64 | Mostly_Perceived_Fear_and_Loathing_of_Reddit             | und      |
|  61 | node/65 | Some_Chinese_Rail_Pics                                   | und      |
|  62 | node/66 | two_panels-two_powerpoints                               | und      |
|  63 | node/67 | The_Imageboard_World_2                                   | und      |
|  64 | node/68 | imageboardworld2_present                                 | und      |
|  65 | node/69 | imageboardworld2_video                                   | und      |
|  66 | node/70 | Links and Resources                                      | und      |
|  67 | node/71 | russian_chanverse_notes                                  | und      |
|  68 | node/72 | lurkmore_to_briefing                                     | und      |
|  69 | node/73 | The_da_1chan_ru_came                                     | und      |
|  70 | node/74 | the_russian_chanverse_part_2                             | und      |
|  71 | node/75 | savetheinternet_public_advisory                          | und      |
|  72 | node/76 | chanverse_review                                         | und      |
|  73 | node/77 | two_major_updates                                        | und      |
|  74 | node/78 | Routine_archival_ceased                                  | und      |
|  75 | node/79 | 19393370_hallo_I'm_from_Futaba                           | und      |
|  76 | node/80 | RIP_Yotsuba_Society_Archives                             | und      |
|  77 | node/81 | YSArchives_4chan                                         | und      |
|  78 | node/82 | 4chan_YSArchives_inducted_to_Stanford_Digital_Repository | und      |
|  79 | node/83 | YS_panel_presentations                                   | und      |
|  80 | node/84 | The_Complete_History_of_4chan                            | und      |
|  81 | node/85 | Basic_Glossary_of_the_Chanverse                          | und      |
|  82 | node/86 | The_Silent_WebM_revolution                               | und      |
|  83 | node/87 | 2channel_Japanese_Wiki_translation                       | und      |

I created this nice markdown table by taking the MySQL Table SELECT query, and changing the middle bar to Markdown format (changed all the `+` signs to `|`). 

To ease the process of matching a node to a shortlink, I used a regex in the KDE Kate editor to match all `node/##` instances, and convert them into markdown links to the site in question. This way, I can just click a link as shown above to find the original title.

* **Find:** `node/(\d+)`
* **Replace:** `[node/\1](http://www.yotsubasociety.org/node/\1)`