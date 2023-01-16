# BeebSID by Martin Barr and Tom Walker

### License

Non-Profit Commercial

### Introduction

BeebSID is an add-on for the BBC Micro that attaches via a ribbon cable
to the 1 MHz Bus and exposes a SID chip as famously employed by the
Commodore 64. It was conceived from an idea by Tom Walker, built by
Martin Barr and first demonstrated playing stunning 8-Bit retro music on
a Master 128 running an early version of [White
Light](/White_Light "wikilink") at [Console Combat / The Homebrew Coding
Geekend](http://www.stairwaytohell.com/sthforums/viewforum.php?f=25) in
Manchester on the 26th July 2009.

Martin has designed, developed and ordered 25 PCBs which he will be
selling for the not-for-profit price of £7. This limited number are
available for pre-order
[now](http://www.stairwaytohell.com/sthforums/viewtopic.php?p=21406#p21406)
and will certainly sell out very quickly.

The hope is that one/some of the many capable hardware builders out
there will volunteer to build and assemble BeebSIDs for the cost of
components so that as many people as possible can benefit from this
tremendous bit of kit.

<table>
<tbody>
<tr class="odd">
<td><div class="floatleft">
<p><a href="/Image:BeebSidVeroboardPrototype.jpg"
title="wikilink">375px|<strong>BeebSID Veroboard
Prototype</strong><br />
<em>Posted: Fri September 04, 2009 13:56</em></a></p>
</div></td>
<td><div class="floatright">
<p><a href="/Image:BeebSID_Iss_2_PCB_Top.JPG"
title="wikilink">375px|<strong>BeebSID Issue 2 Printed Circuit Board
Design Top</strong><br />
<em>Posted: Tue December 01, 2009 22:00</em></a></p>
</div></td>
</tr>
<tr class="even">
<td><p><strong>BeebSID Veroboard Prototype</strong><br />
<em>Posted: Fri September 04, 2009 13:56</em></p></td>
<td><p><strong>BeebSID Issue 2 Printed Circuit Board Design
Top</strong><br />
<em>Posted: Tue December 01, 2009 22:00</em></p></td>
</tr>
</tbody>
</table>

Most of it's obscured by the cable, but the big chip at the left (with
the Commodore logo) is the 8580 SID (which the board is designed for -
6581 SIDs will need at least one modification). There are two other
(smaller) chips which are just 1 MHz bus address decoding, a 9V
regulator, and a few caps dotted around (the two just-visible ones to
the right of the SID are the filter caps, rest are decoupling or related
to voltage regulation).

The big cable is obviously the 1 MHz bus cable. The red/blue at the top
is the power cable (drawing 5V and 12V from the Beeb's auxiliary
connector). The grey cable is a phono cable for audio out - audio is
also output to the 1 MHz bus and should be output through the internal
speaker (or the external connector on a Master) but this doesn't seem to
work on all machines. Besides, the internal speaker doesn't really do
the SID justice!

Coding's fairly simple. The SID registers are described on the net,
though here they're at \$FCEx/\$FCFx instead of \$D4xx on the '64. It
should be easy to modify a C64 SID player to the new addresses, though
Tom's menu system (as shown at shows) uses a different trick - on the
Master you can map RAM into \$Dxxx, so the player is run unmodified and
data is just copied from \$D4xx to \$FCxx as necessary.

The 1 MHz bus allows memory mapped devices (a huge number if required)
to reside at fixed expansion addresses so in the case of a SID, as long
as any and all implementations map the chip registers to the same
addresses then commonality, and hence software compatibility with other
1 MHz bus additions, is assured.

[Discuss
BeebSID](http://www.retrosoftware.co.uk/forum/viewforum.php?f=62)

### Further SID Resources

*Although it's all C64 based, the actual examples are coded in Basic and
6502 assembler so are very easily ported to BeebSID by simply changing
the base address of SID from \$D400 (C64) to \$FC20 (BeebSID). The C64
only used Peek and Poke (our d=?n and ?n=d) so lots of stuff can be
converted in seconds.*

A scanned PDF copy of the C64 Programmers Reference Guide, split by
chapter can be found here:
<http://www.commodore.ca/manuals/c64_programmers_reference/c64-programmers_reference.htm>

The chapter specific to programming sound is here:
<http://www.commodore.ca/manuals/c64_programmers_reference/c64-programmers_reference_guide-04-programming_sound.pdf>

<http://codebase64.org/doku.php?id=base:sid_programming>
<http://www.atarimagazines.com/compute/issue146/G3_SID_simplified.php>
<http://digilander.libero.it/ice00/tsid/index.html>