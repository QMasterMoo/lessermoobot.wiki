Parameters in <> are neccessary and ones in [] are optional

* **!history \<username> [length]** - This will create a log for the particular user for the specified length. By default it'll be 200 messages.
* **!log [length]** - This will create a log of everyone and everything for the specified length. By default it'll be 500 messages. 
* **!nextgame** - with no parameters it'll just give you the list
* **!nextgame \<username>** - will add the username to the list
* **!nextgame remove \<username>** - will remove the username from the list
* **!nextgame clear** - clears the list (which puts in the word EMPTY into the list for clarity
* **!quote** - sends a random quote to the chat!
* **!quote get \<id>** - returns a specified quote
* **!quote add \<quote text here>** - adds a quote
* **!quote remove \<key> \<id>** - Removes the quote from the database. The <key> is the key to confirm deletion and is yes_im_sure by default. It can be changed by editing commandmanager.py
* **!highlight** - Creates a timestamped vod automatically. Inserts into the log and is accessed by saying '!history \<channel>_highlights'