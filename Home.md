Welcome to the osrs-refactor-revision-1 wiki!

Here are a few steps to follow when starting off with a fresh deob to get it connected to your private server.

## Identify and disable RSA
* [What is RSA?](https://www.rune-server.org/runescape-development/rs2-server/tutorials/421353-apollo-enabling-rsa.html)
* [Why it should _not_ be removed, but we do anyway for simplicity](https://www.rune-server.org/runescape-development/rs-503-client-server/informative-threads/134817-why-rsa-isaac-should-not-removed.html)
* [Implementing it server side](https://www.rune-server.org/runescape-development/rs2-client/tutorials/225863-implementing-rsa-real-way.html)

Search for "bigint" in the client

Identify code which follows this structure:

    public void doRSA(final BigInteger var1, final BigInteger var2) {
	    final int var3 = pos;
	    pos = 0;
	    final byte[] var4 = new byte[var3];
	    readBytes(var4, 0, var3);
	    final BigInteger var5 = new BigInteger(var4);
	    final BigInteger var6 = var5.modPow(var1, var2);
	    final byte[] var7 = var6.toByteArray();
	    pos = 0;
	    writeShort(var7.length);
	    appendBytes(var7, 0, var7.length);
    }

The line that matters:

`final BigInteger var6 = var5.modPow(var1, var2);`

To disable RSA, assign var6 equal to var5, instead of var5 modulus. 

`final BigInteger var6 = var5; // .modPow(var1, var2); // do not apply the modulus`

## Disabling ISAAC
Search for 

`    new int[256];`

In all classes. Identify a **final** class which has two integer arrays:

![Image](https://i.gyazo.com/fa532a7545e01aa776f350696a661220.png)

This class will have a method with structure resembling:

![Image](https://i.gyazo.com/f0458271e2319071592ede47b3516415.png)

Comment out the code, and simple return the value 0. 

![Image](https://i.gyazo.com/4d47a3193c4e6ffc63f9a724736bc4c2.png)