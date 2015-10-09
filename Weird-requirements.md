This is a list of things that are required in order for the bot to run. Overtime I plan to minimize this list, but for now it's what I've got to do in case I set it up in a different environment.

* Cronjobs will be needed for checking if the lmb process is running. It'll restart the bot process every hour by executing a script, and every minute it'll run another script to check if it's running which'll execute. Eventually I would like to make the bot a service and see if that provides any functionality. 

* The bot is meant to run on linux. I honestly don't have time to figure out how to make it run on a windows system with it's files, but maybe one day I'll make a fork and convert it to use windows things, but for now, and until pretty much every feature is implemented, it will not be supported on windows.

***

Past Issues/Things:

* ~~Ideally the bot is the only process running (at least with python) on the user. This keeps security high, and confusion among the systems running low. As of now I use witchcraft to make things run consistently.~~ As long as no screen named lmb is made, this shouldn't be an issue, but I'd still advise making your own user because it's a good thing to do.

* ~~You must make the tables and columns yourself. I plan on eventually adding this into the bot in a first time setup type of thing, but as of now you must create the tables yourself. I will likely create another wiki page detailing the structure of the databases.~~ DB structure page made, and tables and columns are now done on startup

* ~~You must make the mysql user and database before running the bot. I think this one is pretty general and I'll eventually write (more like copy and paste from another source) a short tutorial on how to do so.~~ See https://github.com/QMasterMoo/lessermoobot/wiki/MySQL-setup

* ~~The http location of the log will be in /home/lmb/logs/ history/*.txt or log.txt. This'll make the webserver setup properly. See below point.~~ See apache setup guide.

* ~~I think apache needs to be running. I'm no sure on alternatives to apache, but as long as some sort of web software is running with the directory in the above bullet made the default location for the domain you want to use, go for it. What I'm trying to say is make the sub-domain (in my case, <log.website.com>) directed towards the above folder, so the bot files are inaccessible, but the logs are public.~~ See apache setup guide.

* ~~The linux username should be lmb right now. Eventually this may expand to command line arguments with .sh scripts so we don't confuse the home directory locations and such.~~ Not really sure on why I wrote this. Shouldn't be an issue since directories are all relative.

* ~~Ideally the bot is the only process running (at least with python) on the user. This keeps security high, and confusion among the systems running low. As of now I use witchcraft to make things run consistently.~~ As long as no screen named lmb is made, this shouldn't be an issue, but I'd still advise making your own user because it's a good thing to do.