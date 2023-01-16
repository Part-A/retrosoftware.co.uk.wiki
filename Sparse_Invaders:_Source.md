# Sparse Invaders : Source Breakdown

## Introduction

Haven't not developed on the Beeb, I thought it was about time. Within
no time, I had the

6502 instruction set, SWIFT installed with P65 and I was watching the
videos supplied by

Steve. Thus 'sparse invaders' was born.

To develop a game or application on the Beeb, the following knowledge is
needed:

`  1. The idea - as in the game or app you want to develop!`
`  2. Patience!`
`  `

All else can be learnt, by reading and also asking questions. That's
what I did, as I'm sure

a lot on the forum will agree! Please do not be put off by the fact that
it's 6502 assembler.

From my experience the only other assembler as easy as the 6502 is the
8080 (this is from

memory as I last did that in 1984). It has limited register and
instruction set, simple to

pick up - however it does enable you to do some pretty wonderful stuff
on the BBC B. I only

need one example, ELite!

Tools for this development -

` 1 Swift [add link]`
` 2 Beebem [add link]`

Swift is perfect for starting your first project. It contains project
management, text editor

for the source, graphic editor for the sprites and with a simple click
on an icon - it will

build your app and create the disk THEN lauch the BBC B emulator so you
can see it playing.

How EASY is that!!

Going back to Sparse Invaders, I picked Space Invaders as my game of
choice, as to be honest

it's a simple game to write, but not that simple as to not supply a
little challenge while

writing it.

Final thought, when developing, as long as you understand what you need
to code, it's fun. If

you have any confusion then it's time out to comtemplate the problem and
discuss the issue. Programming on the BBC should be fun!!

## Sparse Invaders Source Files

<table border=1>
<tr>
<th>

Source

</th>
<th>

Description

</th>
</tr>
<tr>
<td>

**Main.txt**

</td>
<td>

Starting point, main setup and control loop for game

</td>
</tr>
<tr>
<td>

**BlockDrawer.txt**

</td>
<td>

Basic Block drawer

</td>
</tr>
<tr>
<td>

**Keyboard.txt**

</td>
<td>

Keyboard handler

</td>
</tr>
<tr>
<td>

**Screen.txt**

</td>
<td>

Screen drawing functionality

</td>
</tr>
<tr>
<td>

**Sound.txt**

</td>
<td>

Sound initialization and generation

</td>
</tr>
<tr>
<td>

**Timer.txt**

</td>
<td>

Timer interrupt

</td>
</tr>
<tr>
<td>

**SpriteController.txt**

</td>
<td>

Sprite Controller (Over complex)

</td>
</tr>
<tr>
<td>

**Invaders_Baddies.txt**

</td>
<td>

Setup,draw and control for invaders and mother ship

</td>
</tr>
<tr>
<td>

**Invaders_Bases.txt**

</td>
<td>

Setup, draw and control for the three bases

</td>
</tr>
<tr>
<td>

**Invaders_Bullets.txt**

</td>
<td>

Bullet control.

</td>
</tr>
<tr>
<td>

**Invaders_Hiscore.txt**

</td>
<td>

Hiscore calculations and display

</td>
</tr>
<tr>
<td>

**Invaders_Player.txt**

</td>
<td>

Player control

</td>
</tr>
<tr>
<td>

**Constants.txt**

</td>
<td>

Constants used throughout the game

</td>
</tr>
<tr>
<td>

**Macros.txt**

</td>
<td>

Macros used throughout the game

</td>
</tr>
<tr>
<td>

**Blocks.bin**

</td>
<td>

Block sprite collection

</td>
</tr>
<tr>
<td>

**Boot.bin**

</td>
<td>

Boot txt file - loads main and then runs reloc

</td>
</tr>
<tr>
<td>

**LookUpTable640.bin**

</td>
<td>

640 lookup table used for screen navagation.

</td>
</tr>
<tr>
<td>

**SpriteTest.bin**

</td>
<td>

Main sprites (not really test)

</td>
</tr>
<tr>
<td>

**Relocate.txt**

</td>
<td>

Small code, loaded into 0x880 to relocate invaders down to 0x900

</td>
</tr>
<tr>
<td>

**Beeb-Invaders.swfpj**

</td>
<td>

Swift 4.2.2 (onwards) project file.

</td>
</tr>
<tr>
<td>

**BeebDisk1.ssd**

</td>
<td>

Build disk image

</td>
</tr>
<tr>
<td>

**LICENSE**

</td>
<td>

GPLv3 - Please read.

</td>
</tr>
</table>