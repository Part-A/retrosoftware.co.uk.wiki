# Mixed Grill March (working title) by Jools Henn

### Licence

Software licence TBC

### Introduction

I've been experimenting with *[SWIFT](/SWIFT "wikilink")* lately -
having previously only written Beeb games in BBC BASIC back in the day,
I thought it would be fun (in a kind of masochistic way) to try writing
a game to get myself used to coding in assembler.

The result is a BBC Micro homage to Namco Bandai Games' eccentric
WiiWare title *[Muscle March](/wikipedia:Muscle_March "wikilink")*, a
grey import of which proved particularly popular at
*[Retrovision](http://www.retrovision.org.uk/) 2010*. The player is a
bodybuilder who chases and must match the pose of the muscle man thief
who has stolen a tub of protein powder, as he bashes his way through
walls which have inexplicably been built in the way. At the end of each
of four levels, the player must alternate key tapping rapidly to catch
up and tackle the thief. The controls are A and Z to toggle your
character's left hand, and \* and ? for your character's right hand.

[Discuss Mixed Grill
March](http://www.retrosoftware.co.uk/forum/viewforum.php?f=69)

### Features

- MODE 7 title and instructions screen
- High score table
- Four levels, that gradually get harder as the bodybuilder goes along
  (I haven't even completed it myself yet, although I've got very
  close...)
- Road for the bodybuilder and thief to run on
- Bit where you hammer the keys to catch the thief (with smooth
  single-pixel-horizontal-scrolled road and houses :D)
- Music has arpeggios in to give it some variety
- Death sound
- Game over and completion screens (with game completion bonus based on
  lives remaining)
- Game tells you what level you are on before the level starts

### Status

It's currently running at 56k of assembly source (!! - How on earth did
people cope coding on a real beeb?), which assembles into about 3.3k of
machine code (and 1.7k of gfx on top of that) - so I've still got a bit
of space for more graphics, etc.

### TODO list

- Better character graphics - it would look better if the thief you're
  following doesn't look exactly the same as your bodybuilder
- Bonus for how fast you complete the bash-the-keys sections
- Add some more scrolling stuff on the bash-the-keys sections (think I
  have a little bit of CPU time per frame remaining)
- Add Retro Software [Freeware Loading
  Screen](/Freeware_Loading_Screen "wikilink")

### Sample Screenshots

<table>
<tbody>
<tr class="odd">
<td><p><a href="/Image:Bbcmicromusclemarchhomage.png"
title="wikilink">Image:Bbcmicromusclemarchhomage.png</a><br />
<strong>BBC Micro Mixed Grill March early preview
screenshot</strong><br />
<em>Posted: 18:19, 28 October 2010</em><br />
</p></td>
</tr>
</tbody>
</table>



### Sample Video

Coming soon

### Downloads

[Mixed Grill March 0.1 early
preview](/Media:MixedGrillMarch-0.1.zip "wikilink")

### Development Diary

#### October 2010

*27th October* First preview released.

Current TODO list:

- Make the levels get harder after you get past the first one
- Randomize backgrounds (anyone got a good random number routine?
  currently I'm generating pseudorandom numbers by reading bytes from
  the ROM :))
- Some kind of sound effect when you die
- Some kind of indication that you've completed a level (rather than
  just an extra flag)
- Game Over screen
- High Score table (or at least some record of high score)

#### January 2011

*22nd January*

- Random function is now more random
- Used relocation code, giving me more space. I've got 3,573 bytes
  remaining to use up. There's not much extra code to do, so most of
  that can go on graphics.
- I had a go at running it in an Electron emulator - I was expecting it
  to run really slowly, but strangely it crashed just after trying to
  start the game. Odd, I didn't think I was doing anything
  BBC-specific... I might investigate further (although it would
  probably need a few changes to run at a good speed on the Electron
  anyway).