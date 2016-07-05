## Jagex data types
They swap around the byte order of shorts, tribytes, ints, longs etc just to make it an even larger pain. 

### Extra types:
* S (subtract)
* A (Add)
* N (negative)

### Orders:
* BE (big ending) - default
* LE (little ending)
* Middle ending
* Inverse middle ffs does it ever end

Note: these are all integers. Another [explanation](https://www.rune-server.org/runescape-development/rs2-server/informative-threads/231275-474-depth-analysis-474-protocol.html) thread

| Type | read | write | 
| ---- | ---- | ----- |
| Unsigned, negative byte | ` return (0 - backing[++pos - 1]) & 255;` | `.` |
| Signed negative byte | `.` | `backing[++pos - 1] = (byte) (0 - var1);`  |

### Signed & unsigned
Java default: Signed

Read more on the [Java docs](http://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)

* Signed value ranges from 0 to MAXVALUE
* Unsigned value ranges from (0-(MAXVALUE/2)) to (0+(MAXVALUE/2))

Such as;

| Data Type | Signed range | Unsigned range | * possibilities |
| --------- | ------------ | -------------- | --------- |
| Byte | -127..+128 | 0-255 | 256 |
| short | -16383..16384 | 0-32767 | 32768 |
| int | -1.05b .. 1.05b | 0-2.1b | 2.1b |
| long | -2.15T .. 2.15T | 0-4.3 T | 4.3 trillion |


## Examples

### writing integers 

default: write BE (big end) int. largest shift first. 

		backing[pos - var1 - 4] = (byte) (var1 >> 24);
		backing[pos - var1 - 3] = (byte) (var1 >> 16);
		backing[pos - var1 - 2] = (byte) (var1 >> 8);
		backing[pos - var1 - 1] = (byte) var1;

write LE int (_little end, no shift_ first)

		backing[++pos - 1] = (byte) var1;
		backing[++pos - 1] = (byte) (var1 >> 8);
		backing[++pos - 1] = (byte) (var1 >> 16);
		backing[++pos - 1] = (byte) (var1 >> 24);

write in v1 (middle). shift 8 first. 

		backing[++pos - 1] = (byte) (var1 >> 8);
		backing[++pos - 1] = (byte) var1;
		backing[++pos - 1] = (byte) (var1 >> 24);
		backing[++pos - 1] = (byte) (var1 >> 16);

write Int v2 (reverse middle). shift 8 last

		backing[++pos - 1] = (byte) (var1 >> 16);
		backing[++pos - 1] = (byte) (var1 >> 24);
		backing[++pos - 1] = (byte) var1;
		backing[++pos - 1] = (byte) (var1 >> 8);
___

### reading integers

read LE
    
		return (payload.get() & 0xff)
			| ((payload.get() & 0xff) << 8)
		    | ((payload.get() & 0xff) << 16)
		    | ((payload.get() & 0xff) << 24);

or the default readInt() method of any networking library used

read LE

		return (payload.get() & 0xff)
			| ((payload.get() & 0xff) << 8)
		    | ((payload.get() & 0xff) << 16)
		    | ((payload.get() & 0xff) << 24);

read v1

		return ((payload.get() & 0xff) << 8)
		     | ((payload.get() & 0xff))
		     | ((payload.get() & 0xff) << 24)
		     | ((payload.get() & 0xff) << 16);

read v2 (inverse)

		return ((payload.get() & 0xff) << 16)
			 | ((payload.get() & 0xff) << 24)
			 | ((payload.get() & 0xff))
			 | ((payload.get() & 0xff) << 8);
___