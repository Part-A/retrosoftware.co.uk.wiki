# Pants Invaders by Neil Beresford

[right\|375px\|**Sparse Invaders WIP cover by DaveM.**
*Posted: Dec 04, 2008*](/Image:SparseInvaders-WIPcover.png "wikilink")

### License

Software license TBC

### Introduction

Originally known as *Sparse Invaders*, *Pants Invaders* is a
work-in-progress, naff version of Taito's *Space Invaders*, developed
using [SWIFT](/SWIFT "wikilink") with P65.

This is my first attempt at writing something for the Beeb. The reason
for writing a simple'ish' game like Space Invaders, was to develop the
screen, sprite, keyboard and timers code, plus get a feel for how to
actually do stuff on the Beeb. I plan to re-work the guts of the code
for my next game.

Once the game is feature-complete and I've been through the code once,
I'll provide the complete game and source code for you guys to review
etc. on the site. This will also give newcomers a working example game,
to play and view source code (note, I didn't say great example! LOL),
with documentation on it's workings and the reasoning for it (i.e the
invaders being drawn - in two parts, to keep it running in a frame).

[Discuss Pants
Invaders](http://www.retrosoftware.co.uk/forum/viewtopic.php?f=19&t=222)

### Features

- Simple Text-Block functionality for intro and current level screens.
- Over-Complex Sprite Controller ( I learn the hard way.) This system
  has control for eight sprites active on screen, and store for a total
  of fifteen...
- Simple block sprite drawing, used for the invaders.
- Timer for vertical blank.
- Keyboard functionality - fast code borrowed from a 'friend' ;-)

### Done

Basically, it's the bare bones of the game. This is basically
introduction, level and game over screens. The basic game of 24
invaders, one mother ship and you the player. There is basic score
displayed below right. You fire, invaders and mother ship will explode
and once all the invaders are shot, it moves to the next level - where
it gets a little more difficult.

Would be good to get feedback regarding the progress of the levels. Most
of it is easy to change, apart from the max speed of the invaders, as I
will have increase the size of the block draw. Oh (entering nerd mode)
might try that, then when the last few are there, increase the speed by
a whole pixel! COOL!

I've tried to tidy the flow of the game up a little, would be good to
get feedback on the speed-up in later levels etc.

I'm sort of pleased with the bases, I wasn't sure how they would turn
out as I am using a three-state block system to get 18 (4x8 size)
segments for each base. So, each base uses 3 by 3 character (8x8 size)
blocks - making it easy to draw and collision checking.

### Still To Do

- ~~Invader shooting~~
- ~~Mother ship shooting~~
- ~~bases~~
- ~~a nice scroller with my name in it!~~
- high score
- blocks
- bonus lives
- General smooth flow of levels and polished intro etc.
- Mother ship anim.
- coloured player bullet.
- Better debounce for the menu, on fire.

### Known Issues

- ~~Invaders sometimes sneak a extra down 'step'.~~
- ~~collision detection on the player with the bullets, is a little
  lacking in pixel perfect, so forgive that!~~
- ~~no debounce on fire, so you can flash past the game-over screen.~~
- ~~on entering level 2, aliens fire before they appear on-screen~~
- the invaders continue to keep going in the same direction and wrap to
  the other side of the screen rather than getting to the end of the
  screen, moving down a bit and then changing direction
- there are issues regarding redrawing of the screen e.g. a bullet can
  go right through your ship and the ship is not redrawn and some
  bullets can end up "floating" in the middle of the screen.

### Playable Demo

Supplied as BBC Micro Model B SSD disc images, they will autoboot and
run...

*12 Jan 2009 - Second Alpha Download*
[Pants Invaders v0.2](/Media:PantsInvaders0.2.zip‎ "wikilink")
FIRE - Return/Enter, LEFT - Z, RIGHT - X
*18 Dec 2008 - First Alpha Download*
[Pants Invaders v0.1](http://neilberesford.com/BB/index.php?topic=30.0)

### Sample Screenshots


***Pants Invaders* Pre-Second Alpha Release**

<table>
<tbody>
<tr class="odd">
<td><p><a href="/Image:Pants_Invaders_1812_01.jpg"
title="wikilink">375px|<strong>Title screen</strong><br />
<em>Posted: Dec 19, 2008</em></a><br />
<strong>Title screen</strong><br />
<em>Posted: Dec 19, 2008</em></p></td>
<td><p><a href="/Image:Pants_Invaders_1812_02.jpg"
title="wikilink">375px|<strong>Entering level screen</strong><br />
<em>Posted: Dec 19, 2008</em></a><br />
<strong>Entering level screen</strong><br />
<em>Posted: Dec 19, 2008</em></p></td>
</tr>
<tr class="even">
<td><p><a href="/Image:Pants_Invaders_1812_03.jpg"
title="wikilink">375px|<strong>In-game 1</strong><br />
<em>Posted: Dec 19, 2008</em></a><br />
<strong>In-game 1</strong><br />
<em>Posted: Dec 19, 2008</em><br />
</p></td>
<td><p><a href="/Image:Pants_Invaders_1812_04.jpg"
title="wikilink">375px|<strong>In-game 2</strong><br />
<em>Posted: Dec 19, 2008</em></a><br />
<strong>In-game 2</strong><br />
<em>Posted: Dec 19, 2008</em><br />
</p></td>
</tr>
</tbody>
</table>




***Sparse Invaders* Pre-First Alpha Release**

<table>
<tbody>
<tr class="odd">
<td><p><a href="/Image:SparseInvaders0.jpg"
title="wikilink">375px|<strong>Title screen</strong><br />
<em>Posted: Dec 03, 2008</em></a><br />
<strong>Title screen</strong><br />
<em>Posted: Dec 03, 2008</em></p></td>
<td><p><a href="/Image:SparseInvaders1.jpg"
title="wikilink">375px|<strong>In-game 1</strong><br />
<em>Posted: Dec 03, 2008</em></a><br />
<strong>In-game 1</strong><br />
<em>Posted: Dec 03, 2008</em></p></td>
</tr>
<tr class="even">
<td><p><a href="/Image:SparseInvaders2.jpg"
title="wikilink">375px|<strong>In-game 2</strong><br />
<em>Posted: Dec 03, 2008</em></a><br />
<strong>In-game 2</strong><br />
<em>Posted: Dec 03, 2008</em><br />
</p></td>
<td><p><a href="/Image:SparseInvaders3.jpg"
title="wikilink">375px|<strong>In-game 3</strong><br />
<em>Posted: Dec 03, 2008</em></a><br />
<strong>In-game 3</strong><br />
<em>Posted: Dec 03, 2008</em><br />
</p></td>
</tr>
</tbody>
</table>

