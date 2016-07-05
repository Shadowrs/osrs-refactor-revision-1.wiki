## Jagex data types
They swap around the byte order of shorts, tribytes, ints, longs etc just to make it an even larger pain. 

### Extra types:
* S (subtract)
* A (Add)
* N (negative)

### Orders:
* LE (little ending)
* BE (big ending)
* Middle ending
* Inverse middle ffs does it ever end

### Signed & unsigned
Java default: Signed

Read more on the [Java docs](http://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html)

* Signed value ranges from 0 to MAXVALUE
* Unsigned value ranges from (0-(MAXVALUE/2)) to (0+(MAXVALUE/2))

Such as;

| Data Type | Signed range | Unsigned range | * possibilities |
| --------- | ------------ | -------------- | --------- |
| Byte | 0-255 | -127..+128 | 256 |
| short | 0-32767 | -16383..16384 | 32768 |
| int | 0-2.1b | -1.05b .. 1.05b | 2.1b |
| long | 0-4.3 trillion | .. | 4.3 trillion |


## Examples