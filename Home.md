Welcome to the cloaca wiki!


Architecture
============

There are a few classes handling server operation.

 - Game
 - GameState
 - Player
 - Building

The `GameState` object represents the physical game state, containing
a library of Orders cards, zones for the pool, jacks, and sites and a list
of `Player` objects.
The `Player` and `Building` classes are containers used by `GameState`.
The `Game` class is a high-level object that runs the server, manipulating
the `GameState`, `Player`, and `Building` objects.
Note that there is no separate Card class.

Building class
--------------
`Building` is a container representing a building in GtR. There are lists
of cards for the site, foundation, added building materials, materials
added by the Stairway, and a flag that indicates completion.

Player class
------------
`Player` is a container for all the zones associated with a player.
This includes the hand, camp, stockpile, vault, clientele, buildings,
and influence. Member functions are limited because the rules that apply to
players go beyond the buildings they have completed, possibly including
other player's buildings affected by the Stairway.

GameState class
---------------
`GameState` represents the physical game state, including a list with a `Player`
object for each player. 
Other members include the deck, Jacks, pool, sites, and flags related to the
game state, eg. whose turn it is.
The rules of the game are not enforced by the GameState
object, but physical limits (eg. trying to draw from an empty deck) are enforced.
There are some member functions designed to be make manipulation more convenient,
but they generally do not check legality.

In the current incarnation, there are member functions that print the game state
to stdout, but will likely change.
It is intended that saving the GameState object is enough to be able to restart
a suspended game.

Game class
----------
The `Game` class should maybe be more properly called `Server`.
`Game` has a `GameState` object member which it manipulates while maintaining
the flow of the game.
After initializing the `GameState` and the players' names and turn order, `Game`
begins by calling `take_turn(first_player)`. This method starts the series of
steps that make up a player's turn and eventually lead to calling 
`take_turn(next_player)`. A schematic example, showing the member functions
of Game that are called at each step.

    - take_turn(p1)
      - lead_role_action(p1)                   # asks if/what p1 is leading
      - follow_role_action(p2)                 # asks if p2 is following
        - perform_thinker_action(p2)           # thinking, not leading
      - perform_role_being_led(p1)             # performs role (also clients)
         - perform_craftsman_action(p1)
         - perform_clientele_action(p1, 'Craftsman')
      - perform_role_being_led(p2)
         - perform_clientele_action(p2, 'Craftsman') # p2 still gets clientele
      - end_turn(p1)
        - kids_in_pool()
    - take_turn(p2)
      - ...

The `Game.take_turn(player)` method is called in an external loop. This will
eventually be integrated into the server startup.
The `Game` class is also host to the many "Dialog" methods, described below.

Cards
-----
Cards do not have their own class. Instead, they are passed around as
strings corresponding to the building name (or the material name, for sites).
The `card_manager` module handles conversions from the building name to
coin value, material, role, etc. This module also imports the cards from
a json dictionary of all legal cards, which only includes the I.V. edition.



Player interation : "Dialog" methods
====================================
There are several Dialog methods that are used to interact with the
player, using the rudimentary Python function `raw_input()`.
There is a Dialog for every possible information request from the player.
Here's a non-exhaustive list:

- ThinkerOrLeadDialog()
- UseLatrineDialog()
- UseVomitoriumDialog()
- ThinkerTypeDialog()
- LeadRoleDialog()
- FollowRoleDialog()
- LaborerDialog()
- PatronFromPoolDialog()
- PatronFromDeckDialog()
- PatronFromHandDialog()

The atomicity of these information requests is somewhat arbitrary, but there are
subtleties. For instance, notice that there are separate `PatronFromPool`,
`PatronFromDeck`, and `PatronFromHand` Dialogs, reflecting the possibility
that the Bath allows any of these patron actions to change relevant information,
such as the clientele limit.
However, there is a single `LaborerDialog()` that
asks the player to select card from the pool and a card from his hand
if he has a Dock, all in one go. This is possible because peforming one of
the two modes doesn't affect the other.

These methods are intended as a stop-gap until a proper client can be developed.
They are member functions of the `Game` class, printing the requests directly
to stdout and taking input typed at the command line.
The upgrade path will be to implement the Dialogs as a self-contained 
`LocalTerminalClient` that can register itself with `Game`.
Additional clients, eg. `HTMLClient`, or `GUIClient` could then be devloped
with the same interface.



Turn State Stack
================
The Python stack is currently the way the turn state is tracked.
The `take_turn()` function is called, which calls the `lead_role_action()`
function, etc.
It will be useful to have a separate method of tracking the turn state,
since in principle, we will want to pickle the entire `GameState`, save
it, and load the game later.
Additionally, having a UI display of the current action stack can be
essential for those complicated action sequences (Bath, I'm looking at you).

Ideas?



Building Functionality
======================
Because there is a limited set of buildings that is unlikely to
change, they are implemented by coding them directly into the
game rules.
An alternative would be to provide hooks in the turn sequence and
player actions, and allow scripts associated with each card's
function to hook into these.

Here is the list of buildings that are already implemented:

- Academy
- Aqueduct
- Atrium
- Bar
- Basilica
- Bath
- Circus
- Circus Maximus
- Dock
- Fountain
- Gate
- Insula
- Latrine
- Ludus Magna
- Market
- Road
- Scriptorium
- Storeroom
- Villa
- Vomitorium

And the buildings that are not yet fully implemented:

- Archway
- Amphitheatre
- Bridge
- Catacomb
- Coliseum
- Forum
- Foundry
- Garden
- Palace
- Palisade
- Prison
- School
- Senate
- Sewer
- Shrine
- Stairway
- Statue
- Temple
- Tower
- Wall
