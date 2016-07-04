## How to find a client packet size
Search for _putopcode_ usage in rsbuffer. The method which uses the isaac key method.
Find all uses in the client's source code. 

### Sample packet:

	static final void method17() {
		client.secureBuf.putOpcode(185);
		client.secureBuf.writebyte(0);
	}

These methods write information into the rsbuffer's backing, a byte array which is sent through the internet to the server, then deciphered into an understandable action. 

putopcode - this number is the packet id (185)
writebyte - writes a byte with value '0' 

By having a decent knowledge of the structure of all of the packets, you can mix and match structures until you find out what type of action the packet represents, such as clicking an object, player, npc, button or walking to a Tile.


## Client packet sizes
These are sent to the server when you interact with the client.

| Packet ID     | Size |
| ------------- | ---- |
| x             | cx   |