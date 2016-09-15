# What to do and how to do it
### Arena state machine
* 3 states:
  * 0 = Waiting for enough players
  * 1 = Counting down till start
  * 2 = Running
* States switch at different times:
  * 0 -> 1: Enough people join
  * 1 -> 0: Enough people leave to be < minPlayers
  * 1 -> 2: Countdown finishes
  * 2 -> 0: Person wins or everyone leaves (or one person stays, in which case that person wins)
* There is a `int state` variable in `Arena`, and `public static final int` variables defining each state (for easy reference)
* Just poke around the `Arena` class to see how it all works. Should be pretty clear.

### Implement Arenas into Minigame class
*This one isn't too hard*
* In the `Minigame` class there needs to be methods for:
  * Adding arenas
  * Removing arenas
  * Getting arenas by name
  * (Optional) Getting arenas by player. Note: this would probably use the User class.