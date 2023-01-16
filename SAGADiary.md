# SAGA rework diary

## Background

I've often wondered why the BBC never got graphical versions of the
Scott Adams and Mysterious Adventures games. Yes, the BBC was short of
memory and only had a limited colour palette; but it still should've
been possible to supply some graphics; even mode 7 ones!

So, I've decided that I'm going to add some graphics to the games on a
BBC. My target platform is to fit on a BBC B with standard PAGE &1900
DFS to allow full saving.

## How to start

There are a couple of ways this can be done:

- Hack the current engines to add graphics on a new room.
- Write a new interpreter.

I've decided to go for the second route, even though it would take the
most amount of effort. There's many reasons for this, some due to
laziness (both mine and Brian Howarth - the original author of the
engine), others due to technical constraints.

The most important reason is that there doesn't seem to be just one
engine.