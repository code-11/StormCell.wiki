# Map gen? 
Any actual map gen capabilities was avoided by using a set map. Too much time in general has been spent making map gen systems. If the game works for a given map, and you design the map loading well enough, you can add a map gen system later. 

# Discrete vs analog space/time

It was known that this game would be a strategy game of some sort. A "Map Game". So, the first decision that was made was whether this was to be a game that used turns, or a real time with pause. 

It was known that a turn based system would have been much easier to implement. However, a real time with pause system was chosen. This was done in emulation of existing games, and a desire to avoid longer turns in the later game (although the limited map might have allowed avoiding of this problem to begin with) 

In an attempt to simplify the system, and to emulate existing games, it was decided that the game would use a discrete space system (ie a graph)

# Structure of gamestate:
```
TheGame
   GuiCtrl
      The Map
         Regions
            <Region01>
               Polygon2D (Interior)
               Line2D (Border)
               Army (Polygon2D)
         Nations
      The Panel
```

#Combat System
Interaction of stance, terrain and discoverability.
Because of stance, it was decided that a nation can only have one army on each square. Moving another army in will merge them.


# Battle initiation
Interestingly hard. Battle is something that happens when _two _hostile armies come together. So you have to check:
* What squares have armies on them
* Are those armies hostile to one another (deferred)
* 

What happens if three hostile armies are on the same square?


