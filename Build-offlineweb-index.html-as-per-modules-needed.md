## To build / rebuild the index page:

Go to folder ```/home/mss/offlineweb/mss/indexer/```

Any change to *index.html* should go in *indexer/htmls/\*.html* and running the following command will create index.html

```./indexer.sh```

## To remove reference to content or content tile(s):

One may remove reference to content or a content tile that is not desired without actually removing the content itself.

### e.g. to remove kalite

```mkdir notneeded```

```mv htmls/5-kalite.html notneeded/```

```./indexer.sh```

## Content folders can also be removed:

One may remove unneeded content to reclaim some valuable disk space.

### e.g. For kalite

```rm -rf /home/mssadmin/.kalite```
and remove ```kalite autostart``` from ```/etc/rc.local```

For other content, remove from */srv/www/htdocs/mss/* such as 
* spoken-tutorial
* computer-masti
* textbooks
* rachel
* xowa (also needs removing/commenting in /etc/rc.local)

## Generate reference to documentation in additional language:

 Usage : indexer/indexer.sh --docl10n <lang_code> 

 lang_code - ISO 639-1 code for the additional language desired. Don't use this option if only English is desired.

 lang_string - The language string that will be displayed. For example 'Gujarati' 

 Example: To add Gujarati documentation in addition to the default Enlgish, execute 'indexer.sh --docl10n gu Gujarati' 