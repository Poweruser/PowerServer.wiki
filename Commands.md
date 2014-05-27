PowerServer has a few commands, that you can use to control the server during runtime

`commands`          
This command displays a list of available commands

`help`           
This command displays some general information about the program and a list of supported games, together with their gamespy game names

`setloglevel <loglevel>`
This command has on parameter (Integer 0 - 4), which lets you change the log level during runtime
* 0  -  Very low: only the most important messages will be logged, mostly those that concern the server status
* 1  -  Low: Major errors that dont interrupt the server operation though are logged as well
* 2  -  Normal: Relevant information on the server events are logged as well
* 3  -  High: Minor errors that usually can be ignored are logged as well
* 4  -  Very high: Logs all kinds of error and events

`reload`            
This command reloads the settings file, downloads the master server list and updates the master server addresses

`exit`            
This command shuts down the server. Aliases: shutdown, end, quit, stop