# cn700-stuff
Stuff for VIA CN700 based PCs

### Let me explain

Plenty of old thin clients are based on VIA chipsets and/or CPUs. Their lack of performance, good compatibility with old versions of Windows, and most importantly, availability and price, makes some of them a great target for Windows 9x.

We've already seen that with the HP T5x00/T5x10 series; check the prices in Europe and you'll know what I mean :)

But here's a problem: some of them, which are based on the CN700 chipset, suffer from an issue in combination with the only driver package VIA released for the CN700 on Win98 officially, where after installing it, you'll be greeted with a black screen, a broken resolution/refresh rate combo, major graphical glitches, or even all of the symptoms combined.

VOGONS concluded that this is a "quirkiness" of the boards and thin clients that aren't VIA EPIA, so it turns out all of these affected thin clients are essentially e-waste, right?

Wrong. 

If this problem doesn't manifest on the Wyse Vx0, which also has the CN700 chipset, surely this is just a simple BIOS fix...

It turns out that some of these boards and thin clients (might be newer ones, might even be older ones) ship with a different VBIOS, which kills the Win9x potential.

However, if you take the good VBIOS (from Wyse Vx0), transplant it into a BIOS dump and flash the modified dump back... it works!

### Contents

**This applies for thin clients using Award/Phoenix 6.00PG BIOS.**

In the Clientron U700 archive, you will find the two BIOS dumps I dumped: a newer one and an older one. For the newer one, I created a modded VBIOS version, as well as one with unlocked BIOS settings on top of that (modbin6).

The U700 archive also contains the "good" VBIOS from Wyse Vx0 (E14W6048.ROM).

Use UniFlash for U700.

The Igel D200 archive has the old BIOS, and a new BIOS with replaced VBIOS and unlocked settings.
There is also Winflash in there, as UniFlash does not work on it. Use that on Windows XP. It can do dumping, as well as flashing.

### Issues

**There's always a possibility you'll brick your machine if the BIOS isn't 100% compatible!**

Try doing the dump+mod+flash first. Dump the BIOS, and then use CBROM like this:

`CBROM.EXE backup.bin /vga E14W6048.rom`

Flash it back with UniFlash or Winflash.

On Igel D200, you may lose the digital part of DVI and only have VGA working (through a DVI to VGA adapter).
