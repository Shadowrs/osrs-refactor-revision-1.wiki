## The Player Update protocol
* Pre 570 protocol documentation - [rune-server](https://www.rune-server.org/runescape-development/rs2-server/informative-threads/466575-player-updating-procedure-documentation.html)
* [317 protocol](https://www.rune-server.org/runescape-development/rs2-client/125681-player-updating-procedure.html) documentation (same as above, just by a different user)
* 570+ protocol rune-server


### Raw a.k.a untouched a.k.a non-renamed packet:
This is how the client decodes the packet.

[pastebin](http://pastebin.com/fJt5gGuv) ([raw](http://pastebin.com/raw/fJt5gGuv))

## Renamed player update packet 
This is how the client decodes the packet.

[pastebin](http://pastebin.com/4mMTrMhZ) ([raw](http://pastebin.com/raw/4mMTrMhZ))

## Server implementation

Pastebin (raw) TODO

## Important notes
* If your region is changing, you must send the region packet with xteas before the update packet
* In OSRS, Jagex reverses the bytes of the appearance block. You have to send the information backwards.

		Packet looks = looks(packet, user);
		packet.writeByteS(looks.length()); // varbyte length
		packet.writeReverse(looks.payload().array(), 0, looks.length());

## Result

Once the packet is sent every server cycle (600ms) the client will not disconnect and, providing the encoding on the appearance block is correct, you will see your rendered Character

![alt](https://i.gyazo.com/9fee2a2492e9ee0a7f825ae456113b1a.png)

#### Correct appearance

![alt](https://i.gyazo.com/6a5bc4b64d6200b67d9bffd5daaf009c.png)

## Appearance block

pastebin (raw) TODO