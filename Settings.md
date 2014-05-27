The default settings.cfg of PowerServer:

     [General]      
     publicmode = true      
     masterserverlistsdownloadinterval = 4      
     loglevel = 2      

     [SupportedGames]      
     opflashr      

     [MasterServerLists]      
     https://raw.githubusercontent.com/wiki/poweruser/ofpmonitor/masterservers.txt

**The individual settings explained in detail:**   

## Section: [General]

`publicmode`     
Value type: boolean (true/false)          
* When public mode is enabled, the master server sends out a heartbeat broadcast, every time it receives a heartbeat from a gameserver, to every master server that is listed in the master server list. Additionally it will accept incoming heartbeat broadcasts from the other master servers, but only from those that are included in the configured master server list.
* When public mode is disabled, no heartbeats will be broadcasted to the other master servers. And incoming heartbeat broadcasts are ignored. The master server will also not download the configured master server list and will therefore not attempt to the resolve the listed domains.
        

`masterserverlistsdownloadinterval`                           
Value type: Integer             
This setting defines the interval in hours, in which the master server list will be redownloaded and the master server domains re-resolved to update their IPs, in case there was a IP change for one of them.
        

`loglevel`                
Value type: Integer  (0 - 4)            
This setting defines the amount and detail level of the logged and shown log messages. There are 5 levels:
* 0  -  Very low: only the most important messages will be logged, mostly those that concern the server status
* 1  -  Low: Major errors that dont interrupt the server operation though are logged as well
* 2  -  Normal: Relevant information on the server events are logged as well
* 3  -  High: Minor errors that usually can be ignored are logged as well
* 4  -  Very high: Logs all kinds of error and events

## Section: [SupportedGames]

This section defines all the games that the master server shall manage, if the master server receives messages for other games, it ignores them. But so far there is only one supported game: `opflashr` (OperationFlashpoint: Resistance and Arma:Cold War Assault). The items of this game list, are the game names that gamespy had defined for them. When you enter the command `help` in the console of the master server a list of supported games it displayed with their corresponding game name.

## Section: [MasterServerLists]

This section defines all the master server lists. The current one, that I host on github is the one that OFPMonitor uses as well to look up the available master servers. 

        
