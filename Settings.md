The default settings.cfg of PowerServer:

     [General]      
     publicmode = true      
     masterserverlistsdownloadinterval = 4      
     loglevel = 2
     queryServersOnHeartbeat = true
     maximumServerTimeout = 60

     maximumServersPerHost = 10
     maximumSendViolations = 50
     allowedMinimumSendInterval = 250
     connectionLimitPerClient = 4
     tempBanDuration = 15      

     [SupportedGames]      
     opflashr      

     [MasterServerLists]      
     https://raw.githubusercontent.com/wiki/poweruser/ofpmonitor/masterservers.txt

**The individual settings explained in detail:**   

## Section: [General]

`publicmode`     
Value type: Boolean (true/false)          
* When public mode is enabled, the master server sends out a heartbeat broadcast, every time it receives a heartbeat from a gameserver, to every master server that is listed in the master server list. Additionally it will accept incoming heartbeat broadcasts from the other master servers, but only from those that are included in the configured master server list.
* When public mode is disabled, no heartbeats will be broadcasted to the other master servers. And incoming heartbeat broadcasts are ignored. The master server will also not download the configured master server list and will therefore not attempt to the resolve the listed domains.
        

`masterserverlistsdownloadinterval`                           
Value type: Integer (minimum: 1), time interval in hours             
This setting defines the interval in hours, in which the master server list will be redownloaded and the master server domains re-resolved to update their IPs, in case there was a IP change for one of them.
        

`loglevel`                
Value type: Integer  (0 - 4)            
This setting defines the amount and detail level of the logged and shown log messages. There are 5 levels:
* 0  -  Very low: only the most important messages will be logged, mostly those that concern the server status
* 1  -  Low: Major errors that dont interrupt the server operation though are logged as well
* 2  -  Normal: Relevant information on the server events are logged as well
* 3  -  High: Minor errors that usually can be ignored are logged as well
* 4  -  Very high: Logs all kinds of error and events

`queryServersOnHeartbeat`              
Value type: Boolean (true/false)          
When this setting is enabled, a status query is sent to the game server every time a heartbeat or a heartbeat broadcast is received from/for it, no matter if the query is necessary or not. This might be useful in the future to keep the master server updated about the game server's status, if that is every going to get used. When disabled, the status queries are only sent, when the master server 
* checks whether a new server is reachable
* the server stopped sending heartbeats, then the master server checks for a short time if it still replies by sending back 

`maximumServerTimeout`          
Value type: Integer (minimum: 20), time duration in minutes             
This setting defines the maximum amount of time a server can not send heartbeats and not reply to queries, before it is removed from the server list. 15 minutes after the last received heartbeat/heartbeat broadcast, the master server will start sending 5 queries that are evenly spread over the course of the remaining timeout time.

`maximumServersPerHost`         
Value type: Integer, allowed maximum of servers on one IP        
This setting limits the amount of servers that a hoster is allowed to operate on the same host/IP.       
When a hoster exceeds this limit, the master server removes all reporting servers for that IP and issues a         
temporary ban for it. This is done to prevent the same of someone spamming the server list with fake servers          
 
`allowedMinimumSendInterval`            
Value type: Integer, time interval in milliseconds                   
This setting defines the minimal time interval (in milliseconds) between incoming UDP messages from distinct hosts, that can be considered as normal operation. Is the time between two messages lower than the specified interval, it is counted as a violation for that host. If a host obtains more violations than set in the setting `maximumSendViolations`, a temporary ban is issued for this host and all following udp messages from that host are ignored, until the ban is lifted.

`maximumSendViolations`                             
Value type: Integer, violations count              
This setting defines the maximum violations of the minimum send interval (defined in `allowedMinimumSendInterval`) a host can get, before receiving a temporary ban. Do not set this barrier too low, as it might hit some legit game servers as well, when there is much traffic.

`connectionLimitPerClient`            
Value type: Integer, connection count          
The maximum number of simultaneously open TCP connections a client may have. If this limit is exceeded by a client, it receives a temporary ban for the duration set in `tempBanDuration`

`tempBanDuration`            
Value type: Integer, time duration in minutes                      
This setting defines the duration (in minutes) of a temporary ban. When that duration is passed, the ban is lifted, and messages from the once banned host may be received and processed again.

## Section: [SupportedGames]

This section defines all the games that the master server shall manage, if the master server receives messages for other games, it ignores them. But so far there is only one supported game: `opflashr` (OperationFlashpoint: Resistance and Arma:Cold War Assault). The items of this game list, are the game names that gamespy had defined for them. When you enter the command `help` in the console of the master server a list of supported games it displayed with their corresponding game name.

## Section: [MasterServerLists]

This section defines all the master server lists. The current one, that I host on github is the one that OFPMonitor uses as well to look up the available master servers. 

        
