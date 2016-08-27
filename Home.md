Welcome to the osrs-refactor-revision-1 wiki!

Here are a few steps to follow when starting off with a fresh deob to get it connected to your private server. It is suggested to follow these steps in the following order. 

### The basics 

1. [Disable RSA](https://github.com/Shadowrs/osrs-refactor-revision-1/wiki/How-to-disable-RSA)
2. [Disable ISAAC](https://github.com/Shadowrs/osrs-refactor-revision-1/wiki/How-to-disable-ISAAC)
3. [Change the cache loading directory](https://github.com/Shadowrs/osrs-refactor-revision-1/wiki/Change-the-cache-directory)
4. Identify ALL [client-to-server packet sizes](https://github.com/Shadowrs/osrs-refactor-revision-1/wiki/Client-packet-sizes) (takes a bit)
5. Locate [server-to-client packet size array](https://github.com/Shadowrs/osrs-refactor-revision-1/wiki/Locate-server-packet-sizes) (takes seconds compared to #4)

### The login protocol
Investigate the Login protocol (TODO)

After you have completed the login protocol, when you login it will look this the below picture. You cannot move, and will disconnect within a couple of seconds. To stop the disconnection, you need to send the _player update packet_ from the server to the client. 

### The Player Update protocol
[See this page](https://github.com/Shadowrs/osrs-refactor-revision-1/wiki/Player-Update-protocol)

### Cache tools for revision 400+ file system
[Free's cache library](https://www.rune-server.org/runescape-development/rs2-client/projects/633134-rs2-cache-library.html) - based on [Bubbletan's RSCEL library](https://www.rune-server.org/runescape-development/rs2-client/tools/583241-runescape-cache-editing-library.html)

### Other
* File server / Update protocol [rune-server](https://www.rune-server.org/runescape-development/rs-503-client-server/informative-threads/191916-update-protocol.html)

### Notable protocol information which you might miss
* Player update -> appearance mask -> size (byte) then packed data is written in reverse
* 317 Npc updating -> the amount of bits used to write the 'npc type' value changes from 12-14 in some servers.
* Clients will always disconnect if client packet sizes are not 100% correct.
* When disabling RSA, disable it properly (only the scrambling) and don't disable the actual method. The method writes a byte of data to indicate the size (in bytes) for the block of RSA data. 
* The remaining data written during login included and after the players Username uses XTEA to scramble data further. 