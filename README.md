# Metal Gear for X68000

An unofficial fan port of Konami's *Metal Gear* (MSX2, 1987) to the Sharp X68000.
Not affiliated with, authorised by, or endorsed by Konami.

**→ https://saebaryo.github.io/metalgear-x68000/**

This repository holds the distribution page and nothing else.

## What the page does

Drop in a ROM file you already own. The page converts it in your browser and gives
you `MetalGearX68k.xdf`, a bootable floppy disk image for the X68000.

Your ROM is never uploaded — the conversion runs entirely on your own machine, and
the page works even with the network disconnected.

**No game data is published here.** Neither this repository nor the file you download
contains any Konami asset; the graphics, text and music on your disk image are
converted from the ROM you supply.

The port has been run on real hardware, XEiJ, XM6 TypeG, and the MiSTer FPGA
X68000 core.

## Terms

Free of charge, non-commercial, not for sale. If you paid for this, you paid
someone who had no right to charge you.

*Metal Gear* and everything in it belong to Konami.

## Note for the author

`index.html` in this repository is **generated**. Do not edit it here — it is
overwritten by `make web` in the development workspace. Make changes there.
