## The Player Update protocol
* Pre 570 protocol documentation - [rune-server](https://www.rune-server.org/runescape-development/rs2-server/informative-threads/466575-player-updating-procedure-documentation.html)
* [317 protocol](https://www.rune-server.org/runescape-development/rs2-client/125681-player-updating-procedure.html) documentation (same as above, just by a different user)
* 570+ protocol rune-server


### Raw a.k.a untouched a.k.a non-renamed packet:
This is how the client decodes the packet.


	static final void method549() {
		client.anInt1904 = 0;
		client.anInt1910 = 0;
		client.aClass104_Sub21_Sub1_1963.method624();
		int var0 = client.aClass104_Sub21_Sub1_1963.method625(1);
		int var1;
		int var2;
		int var3;
		int var4;
		int var5;
		if (var0 != 0) {
			var1 = client.aClass104_Sub21_Sub1_1963.method625(2);
			if (var1 == 0)
				client.anIntArray1911[++client.anInt1910 - 1] = 2047;
			else if (var1 == 1) {
				var2 = client.aClass104_Sub21_Sub1_1963.method625(3);
				Class81.aClass104_Sub18_Sub16_Sub7_Sub1_644.method934(var2, false);
				var3 = client.aClass104_Sub21_Sub1_1963.method625(1);
				if (var3 == 1)
					client.anIntArray1911[++client.anInt1910 - 1] = 2047;
			} else if (var1 == 2) {
				var2 = client.aClass104_Sub21_Sub1_1963.method625(3);
				Class81.aClass104_Sub18_Sub16_Sub7_Sub1_644.method934(var2, true);
				var3 = client.aClass104_Sub21_Sub1_1963.method625(3);
				Class81.aClass104_Sub18_Sub16_Sub7_Sub1_644.method934(var3, true);
				var4 = client.aClass104_Sub21_Sub1_1963.method625(1);
				if (var4 == 1)
					client.anIntArray1911[++client.anInt1910 - 1] = 2047;
			} else if (var1 == 3) {
				Class12.anInt73 = client.aClass104_Sub21_Sub1_1963.method625(2);
				var2 = client.aClass104_Sub21_Sub1_1963.method625(7);
				var3 = client.aClass104_Sub21_Sub1_1963.method625(1);
				if (var3 == 1)
					client.anIntArray1911[++client.anInt1910 - 1] = 2047;

				var4 = client.aClass104_Sub21_Sub1_1963.method625(7);
				var5 = client.aClass104_Sub21_Sub1_1963.method625(1);
				Class81.aClass104_Sub18_Sub16_Sub7_Sub1_644.method933(var2, var4, var5 == 1);
			}
		}

		var0 = client.aClass104_Sub21_Sub1_1963.method625(8);
		if (var0 < client.anInt1994)
			for (var1 = var0; var1 < client.anInt1994; ++var1)
				client.anIntArray2048[++client.anInt1904 - 1] = client.anIntArray1909[var1];

		if (var0 > client.anInt1994)
			throw new RuntimeException("");
		else {
			client.anInt1994 = 0;

			int var7;
			int var8;
			for (var1 = 0; var1 < var0; ++var1) {
				var2 = client.anIntArray1909[var1];
				final Class104_Sub18_Sub16_Sub7_Sub1 var6 = client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var2];
				var4 = client.aClass104_Sub21_Sub1_1963.method625(1);
				if (var4 == 0) {
					client.anIntArray1909[++client.anInt1994 - 1] = var2;
					var6.anInt1739 = client.anInt1799;
				} else {
					var5 = client.aClass104_Sub21_Sub1_1963.method625(2);
					if (var5 == 0) {
						client.anIntArray1909[++client.anInt1994 - 1] = var2;
						var6.anInt1739 = client.anInt1799;
						client.anIntArray1911[++client.anInt1910 - 1] = var2;
					} else if (var5 == 1) {
						client.anIntArray1909[++client.anInt1994 - 1] = var2;
						var6.anInt1739 = client.anInt1799;
						var7 = client.aClass104_Sub21_Sub1_1963.method625(3);
						var6.method934(var7, false);
						var8 = client.aClass104_Sub21_Sub1_1963.method625(1);
						if (var8 == 1)
							client.anIntArray1911[++client.anInt1910 - 1] = var2;
					} else if (var5 == 2) {
						client.anIntArray1909[++client.anInt1994 - 1] = var2;
						var6.anInt1739 = client.anInt1799;
						var7 = client.aClass104_Sub21_Sub1_1963.method625(3);
						var6.method934(var7, true);
						var8 = client.aClass104_Sub21_Sub1_1963.method625(3);
						var6.method934(var8, true);
						final int var9 = client.aClass104_Sub21_Sub1_1963.method625(1);
						if (var9 == 1)
							client.anIntArray1911[++client.anInt1910 - 1] = var2;
					} else if (var5 == 3)
						client.anIntArray2048[++client.anInt1904 - 1] = var2;
				}
			}

			Class104_Sub18_Sub16_Sub7_Sub1 var10;
			for (; client.aClass104_Sub21_Sub1_1963.method626(client.anInt1929) >= 11; var10.method933(
					var5 + Class81.aClass104_Sub18_Sub16_Sub7_Sub1_644.anIntArray1745[0],
					var3 + Class81.aClass104_Sub18_Sub16_Sub7_Sub1_644.anIntArray1746[0], var7 == 1)) {
				var0 = client.aClass104_Sub21_Sub1_1963.method625(11);
				if (var0 == 2047)
					break;

				boolean var14 = false;
				if (null == client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var0]) {
					client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var0] = new Class104_Sub18_Sub16_Sub7_Sub1();
					if (null != client.aClass104_Sub21Array2030[var0])
						client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var0]
								.method950(client.aClass104_Sub21Array2030[var0]);

					var14 = true;
				}

				client.anIntArray1909[++client.anInt1994 - 1] = var0;
				var10 = client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var0];
				var10.anInt1739 = client.anInt1799;
				var3 = client.aClass104_Sub21_Sub1_1963.method625(5);
				if (var3 > 15)
					var3 -= 32;

				var4 = client.anIntArray1817[client.aClass104_Sub21_Sub1_1963.method625(3)];
				if (var14)
					var10.anInt1698 = var10.anInt1725 = var4;

				var5 = client.aClass104_Sub21_Sub1_1963.method625(5);
				if (var5 > 15)
					var5 -= 32;

				var7 = client.aClass104_Sub21_Sub1_1963.method625(1);
				var8 = client.aClass104_Sub21_Sub1_1963.method625(1);
				if (var8 == 1)
					client.anIntArray1911[++client.anInt1910 - 1] = var0;
			}

			client.aClass104_Sub21_Sub1_1963.method629();

			for (var0 = 0; var0 < client.anInt1910; ++var0) {
				var1 = client.anIntArray1911[var0];
				var10 = client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var1];
				var3 = client.aClass104_Sub21_Sub1_1963.method570();
				if ((var3 & 64) != 0)
					var3 += client.aClass104_Sub21_Sub1_1963.method570() << 8;

				if ((var3 & 4) != 0) {
					var4 = client.aClass104_Sub21_Sub1_1963.method571();
					var5 = client.aClass104_Sub21_Sub1_1963.method570();
					var7 = client.aClass104_Sub21_Sub1_1963.method570();
					var8 = client.aClass104_Sub21_Sub1_1963.anInt1172;
					if ((null != var10.aString1780) && (var10.aClass85_1770 != null)) {
						boolean var15 = false;
						if ((var5 <= 1) && Class34.method166(var10.aString1780))
							var15 = true;

						if (!var15 && (client.anInt1906 == 0)) {
							client.aClass104_Sub21_1885.anInt1172 = 0;
							client.aClass104_Sub21_Sub1_1963.method577(client.aClass104_Sub21_1885.aByteArray1174, 0,
									var7);
							client.aClass104_Sub21_1885.anInt1172 = 0;
							final String var11 = Class104_Sub18_Sub17_Sub2
									.method879(Class80.method351(Class50.method224(client.aClass104_Sub21_1885)));
							var10.aString1723 = var11.trim();
							var10.anInt1731 = var4 >> 8;
							var10.anInt1749 = var4 & 255;
							var10.anInt1713 = 150;
							if ((var5 != 2) && (var5 != 3)) {
								if (var5 == 1)
									Class15.method60(1, Class72.method335(0) + var10.aString1780, var11);
								else
									Class15.method60(2, var10.aString1780, var11);
							} else
								Class15.method60(1, Class72.method335(1) + var10.aString1780, var11);
						}
					}

					client.aClass104_Sub21_Sub1_1963.anInt1172 = var8 + var7;
				}

				if ((var3 & 2) != 0) {
					var4 = client.aClass104_Sub21_Sub1_1963.method588();
					final byte[] var12 = new byte[var4];
					final Class104_Sub21 var13 = new Class104_Sub21(var12);
					client.aClass104_Sub21_Sub1_1963.method617(var12, 0, var4);
					client.aClass104_Sub21Array2030[var1] = var13;
					var10.method950(var13);
				}

				if ((var3 & 256) != 0) {
					var10.anInt1697 = client.aClass104_Sub21_Sub1_1963.method570();
					var10.anInt1734 = client.aClass104_Sub21_Sub1_1963.method607();
					var10.anInt1733 = client.aClass104_Sub21_Sub1_1963.method570();
					var10.anInt1721 = client.aClass104_Sub21_Sub1_1963.method576();
					var10.anInt1708 = client.aClass104_Sub21_Sub1_1963.method594() + client.anInt1799;
					var10.anInt1737 = client.aClass104_Sub21_Sub1_1963.method571() + client.anInt1799;
					var10.anInt1738 = client.aClass104_Sub21_Sub1_1963.method607();
					var10.anInt1744 = 1;
					var10.anInt1735 = 0;
				}

				if ((var3 & 32) != 0) {
					var10.anInt1716 = client.aClass104_Sub21_Sub1_1963.method595();
					if (var10.anInt1716 == '\uffff')
						var10.anInt1716 = -1;
				}

				if ((var3 & 128) != 0) {
					var10.anInt1717 = client.aClass104_Sub21_Sub1_1963.method594();
					var10.anInt1718 = client.aClass104_Sub21_Sub1_1963.method593();
				}

				if ((var3 & 16) != 0) {
					var4 = client.aClass104_Sub21_Sub1_1963.method594();
					if (var4 == '\uffff')
						var4 = -1;

					var5 = client.aClass104_Sub21_Sub1_1963.method607();
					Class75.method342(var10, var4, var5);
				}

				if ((var3 & 512) != 0) {
					var10.anInt1727 = client.aClass104_Sub21_Sub1_1963.method593();
					var4 = client.aClass104_Sub21_Sub1_1963.method574();
					var10.anInt1709 = var4 >> 16;
					var10.anInt1730 = client.anInt1799 + (var4 & '\uffff');
					var10.anInt1728 = 0;
					var10.anInt1729 = 0;
					if (var10.anInt1730 > client.anInt1799)
						var10.anInt1728 = -1;

					if (var10.anInt1727 == '\uffff')
						var10.anInt1727 = -1;
				}

				if ((var3 & 1024) != 0) {
					var4 = client.aClass104_Sub21_Sub1_1963.method576();
					var5 = client.aClass104_Sub21_Sub1_1963.method588();
					var10.method935(var4, var5, client.anInt1799);
					var10.anInt1714 = client.anInt1799 + 300;
					var10.anInt1693 = client.aClass104_Sub21_Sub1_1963.method570();
					var10.anInt1715 = client.aClass104_Sub21_Sub1_1963.method607();
				}

				if ((var3 & 1) != 0) {
					var10.aString1723 = client.aClass104_Sub21_Sub1_1963.method608();
					if (var10.aString1723.charAt(0) == 126) {
						var10.aString1723 = var10.aString1723.substring(1);
						Class15.method60(2, var10.aString1780, var10.aString1723);
					} else if (Class81.aClass104_Sub18_Sub16_Sub7_Sub1_644 == var10)
						Class15.method60(2, var10.aString1780, var10.aString1723);

					var10.anInt1731 = 0;
					var10.anInt1749 = 0;
					var10.anInt1713 = 150;
				}

				if ((var3 & 8) != 0) {
					var4 = client.aClass104_Sub21_Sub1_1963.method576();
					var5 = client.aClass104_Sub21_Sub1_1963.method588();
					var10.method935(var4, var5, client.anInt1799);
					var10.anInt1714 = 300 + client.anInt1799;
					var10.anInt1693 = client.aClass104_Sub21_Sub1_1963.method576();
					var10.anInt1715 = client.aClass104_Sub21_Sub1_1963.method570();
				}
			}

			for (var0 = 0; var0 < client.anInt1904; ++var0) {
				var1 = client.anIntArray2048[var0];
				if (client.anInt1799 != client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var1].anInt1739)
					client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[var1] = null;
			}

			if (client.aClass104_Sub21_Sub1_1963.anInt1172 != client.anInt1929)
				throw new RuntimeException(client.aClass104_Sub21_Sub1_1963.anInt1172 + "," + client.anInt1929);
			else
				for (var0 = 0; var0 < client.anInt1994; ++var0)
					if (client.aClass104_Sub18_Sub16_Sub7_Sub1Array1937[client.anIntArray1909[var0]] == null)
						throw new RuntimeException(var0 + "," + client.anInt1994);
		}
	}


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

## Appearance block


	private Packet looks(PacketBuilder packet, Player user) {
		Appearance looks = user.getAppearance();
		PacketBuilder lookbuf = new PacketBuilder();
		
		lookbuf.writeByte(looks.getGender()); // gender
		lookbuf.writeByte(user.getPrayers().getPkIcon());
		lookbuf.writeByte(user.getPrayers().getHeadIcon());

		if (looks.isInvisible()) {//will appear on the minimap to others, just not visible. still in other peoples player updating.
			for (int i = 0; i < 12; i++) {
				lookbuf.writeByte(0);
			}
		} else if (looks.isNpc()) {
			lookbuf.writeLEShort(-1);
			lookbuf.writeLEShort(looks.getNpcId());
		} else {
			for (int i = 0; i < 4; i++) {//slot 0-3 aka 
				if (valid(user, i)) {
					lookbuf.writeLEShort(0x200 + worn(user, i));//512 + x
				} else {
					lookbuf.writeByte(0);
				}
			}
			
			// arms, for armless platebodies or chainmail
			lookbuf.writeLEShort(valid(user, EquipSlot.PLATE_SLOT)
					? 0x200 + worn(user, 4) : 0x100 + looks.getLook(Looks.ARMS)); // chest 256+x

			// shield has no appearance
			if (valid(user, EquipSlot.SHIELD_SLOT)) {
				lookbuf.writeLEShort(0x200 + worn(user, 5));//512 + x
			} else {
				lookbuf.writeByte(0);
			}
			
			// item chest again :O
			Item chest = user.getEquipment().getSlot(EquipSlot.PLATE_SLOT);
			lookbuf.writeLEShort(!valid(user, EquipSlot.PLATE_SLOT) || !ItemData.isFullBody(chest)
					? 0x100 + looks.getLook(Looks.CHEST) : 0x200 + chest.getId());//512 +plate
			
			// player legs
			lookbuf.writeLEShort(!valid(user, EquipSlot.LEGS_SLOT) 
					? 0x100 + looks.getLook(Looks.LEGS) : 0x200 + worn(user, 7));
			
			// player's head
			Item hat = user.getEquipment().getSlot(EquipSlot.HELMET_SLOT);
			if (valid(user, 0) && (ItemData.isFullHat(hat) || ItemData.isFullMask(hat))) {
				lookbuf.writeByte(0); // don't send our head
			} else {
				lookbuf.writeLEShort(0x100 + looks.getLook(Looks.HEAD));
			}
			
			// hands
			lookbuf.writeLEShort(!valid(user, EquipSlot.GLOVES_SLOT) 
					? 0x100 + looks.getLook(Looks.HANDS) : 0x200 + worn(user, 9));
			
			// feet
			lookbuf.writeLEShort(!valid(user, EquipSlot.BOOTS_SLOT )
					? 0x100 + looks.getLook(6) : 0x200 + worn(user, 10));
			
			// beard
			if (hat != null && ItemData.isFullMask(hat)) {
				lookbuf.writeByte(0);
			} else {
				lookbuf.writeLEShort(0x100 + looks.getLook(Looks.BEARD));
			}
			//colors was here with non vis non pnpc
		}
		for (int colour : looks.getColoursArray()) {
			lookbuf.writeByte(colour);
		}
		lookbuf.writeLEShort(user.getVariables().getStandAnimation());//stand
		lookbuf.writeLEShort(user.getVariables().getTurnAnimation());//stand turn
		lookbuf.writeLEShort(user.getVariables().getWalkAnimation());//walk
		lookbuf.writeLEShort(user.getVariables().getTurn180Animation());//turn 180
		lookbuf.writeLEShort(user.getVariables().getTurn90Clockwise());//turn 90 cw
		lookbuf.writeLEShort(user.getVariables().getTurn90CounterClockwise());//turn 90 ccw
		lookbuf.writeLEShort(user.getVariables().getRunAnimation());//run

		lookbuf.writeString(user.attribOr(AttribKey.displayname, user.getName())); // display name
		lookbuf.writeByte(user.getSkills().getCombatLevel()); // combat level
		lookbuf.writeLEShort(0); // skill level?
		return lookbuf.toPacket();
	}