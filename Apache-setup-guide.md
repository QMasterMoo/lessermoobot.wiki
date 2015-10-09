**Note: even if this is setup incorrectly, the bot will still generate logs, they just won't be available without going through ftp**


I'll introduce you to my friend digital ocean. I'm sorry that I'm linking to an external site, but I honestly am not experienced enough to write a guide. https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts

After creating the site, I advise that you make the make the `DocumentRoot` directed towards the logs folder in your lessermoobot installation. In my case it's directed towards `DocumentRoot /home/lessermoobot/logs` but can be set towards any directory you please. Just be cautious that you make that directory available to anyone.

Once all is said and done, when you go to the `ServerName` in your browser you should come up with something like this ![](http://i.imgur.com/Roq8rKi.png) (assuming the bot has ran and generated a log, otherwise you'll just get a message that nothing is there and whatnot).

If anything is not addressed in here please make an issue and I'll include it.






