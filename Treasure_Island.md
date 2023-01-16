# Treasure Island by PaulDv

### License

Software license TBC

### Introduction

A BBC micro conversion of [Treasure
Island](/wikipedia:Treasure_Island_(video_game) "wikilink"), a fairly
simple maze game from 1985 by Greg Duddle originally supplied with the
[Commodore Plus/4](/wikipedia:Commodore_Plus/4 "wikilink"), and based on
the [classic 1883 novel](/wikipedia:Treasure_Island "wikilink") by
[Robert Louis Stevenson](/wikipedia:Robert_Louis_Stevenson "wikilink").
Played over an 8x8 grid of flip-screens, the aim is to explore the
island, as Jim Hawkins, to find the treasure, collect certain items, and
deal with any pirates that get in your way. Once you've found the
treasure you have to run back to the ship through the maze with Long
John Silver in hot pursuit.

> :D It's really easy to get into and play. There are a few areas where
> quick reflexes are required and there's a strategic element to it that
> creates some level of difficulty. Most people could probably get to
> the treasure after a few attempts, but the final chase sequence is the
> real killer. Getting a score of 100% is also quite difficult,
> everything has to be done in exactly the right order.

[Discuss Treasure
Island](http://www.retrosoftware.co.uk/forum/viewforum.php?f=50)

### Status

So far I've mapped all the game screens, enemies, collectibles and point
allocations. The next task is drawing the graphics and writing the code
to display them on the game map.

It looks like I underestimated just how difficult an Electron version is
going to be. Colour plays an important part in the game so this pretty
much dictates the use of mode 2. I wasn't aware that on the Elk, modes
0-3 slow down the processor so much. :o

Anyway, I've tried running the code in Elkulator and, so far, it all
works okay. It's not the end of the world if the background graphics
take a bit longer to redraw. I'll concentrate on optimising the player
and enemy sprite rendering. Hopefully, the game should still be playable
even at the slower speed.



### Sample Screenshots

<table>
<tbody>
<tr class="odd">
<td><p><a href="/Image:Treasure_Island_C+4_Screenshot1.gif"
title="wikilink">375px|<strong>Treasure Island Commodore Plus/4 in-game
screenshot</strong><br />
<em>Posted: 11:59, 6 July 2009</em></a><br />
<strong>Treasure Island Commodore Plus/4 in-game
screenshot</strong><br />
<em>Posted: 11:59, 6 July 2009</em></p></td>
<td><p><br />
</p></td>
</tr>
</tbody>
</table>



### Sample Video

Coming soon

### Development Diary

#### July 2009

Coming soon