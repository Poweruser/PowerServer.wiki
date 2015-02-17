PowerServer has a few commands, that you can use to control the server during runtime

`commands`          
This command displays a list of available commands

`addserver <gamespy game name> <Address:QueryPort>`           
This command adds a new server to the specified game's server list by simulating a heartbeat from it.
In public mode, manually added servers issue heartbeat broadcasts on every incoming query reply. Query requests are usually sent when a server is about to reach the maximum timeout duration.

`banip <Address> [time duration]`           
This command adds the IP address to the master servers banlist. The issued ban may be temporary by specifying a time duration in the following format:           
The time duration is a combination of an integer followed by a time unit key. Multiple durations of different units can be combined, without spaces in between. Possible time unit keys are: M (months), w (weeks), d (days), h (hours), m (minutes), s (seconds)              
Examples: 3d (3 days), 2h30m (2 hours and 30 minutes), 1h20m10s (1 hour 20 minutes and 10 seconds)

`help`           
This command displays some general information about the program and a list of supported games, together with their gamespy game names

`setloglevel <loglevel>`
This command has one parameter (Integer 0 - 4), and lets you change the log level during runtime
* 0  -  Very low: only the most important messages will be logged, mostly those that concern the server status
* 1  -  Low: Major errors that dont interrupt the server operation though are logged as well
* 2  -  Normal: Relevant information on the server events are logged as well
* 3  -  High: Minor errors that usually can be ignored are logged as well
* 4  -  Very high: Logs all kinds of error and events

`reload`            
This command reloads the settings file, downloads the master server list and updates the master server addresses

`exit`            
This command shuts down the server. Aliases: shutdown, end, quit, stop