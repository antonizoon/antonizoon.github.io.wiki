The **4archive**, one of the few selective public archives of 4chan data, shut down on May 7th, 2015.

## Exporting from MySQL Dump

The first step was to convert the MySQL Dump into a manageable offline database. I decided to choose SQLite, since it is a portable and simple SQL Database format. (Later on, I might look into CouchDB or MongoDB due to the workings of our chan.zip format).

I used this handy conversion script (and modified it to use mawk), and ran it overnight on my handy Linux server.

https://gist.github.com/esperlu/943776

## Wgetting all the Imgur/Imageshack Images

The next step is to obtain all the Imgur/Imageshack images. 4archive was unique in that it hosted no images, instead depending on third-party services to do the hard work.

However, it's a good idea to keep these images archived in the Internet Archive, so we need to make a list of images to scrape. Another good idea is to sort them by chan.zip style folders.

## Displaying the Threads

The next step was to export all the threads from this database into chan.zip format, which can then be hosted on Github Pages.

### JSON Templating

This meant that we finally needed to implement the JSON Templating system, using Jinja2 or such.