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