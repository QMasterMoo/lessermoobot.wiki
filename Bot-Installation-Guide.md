### Requirements: ###
* Python 2.7
* Linux Based Operating System, I will be using Ubuntu for this guide
* MySQL [guide](https://github.com/QMasterMoo/lessermoobot/wiki/MySQL-setup)
* Basic knowledge of shell/bash (I'm not very good at explaining, so you may have to assume things, sorry)
* Apache 2 [guide](https://github.com/QMasterMoo/lessermoobot/wiki/Apache-setup-guide)
* See [this](https://github.com/QMasterMoo/lessermoobot/wiki/Weird-requirements) for any misc. things

### Suggested: ###
* Make the bot process the only process on the user to prevent conflict amongst the bot and other processes
* etc.

### Steps: ###
1. As root (in the linux terminal) type `sudo adduser <user name>` and then enter the desired password. 
1. Login as the linux user using the information you entered above **everything following this will be as the user**
1. Upload the bot files into the user's home directory. (i.e. if the user is lmb, it will be in /home/lmb/)
1. As the user type `crontab -e` and then after the lines of # put this `* * * * * python ./startup.py` on a line and `0 * * * * sh ./startBot.sh` on another. This will make your bot automatically restart every hour and restart if it crashes.
1. Edit all of the settings in botcore/config to what you need. The twitch password is from https://twitchapps.com/tmi/ which provides you with an open authentication key.
1. Type `sh ./startBot.sh` and start the bot



