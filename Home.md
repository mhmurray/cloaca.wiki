Welcome to the cloaca wiki!

The repository name has changed. Update your remote url locally:

`git remote set-url origin https://github.com/mhmurray/cloaca.git`

with appropriate changes for git or ssh protocols. Github sets up automatic redirects for the old name, `gloryhole`, but this was deemed inappropriate.


Design thoughts
===============

GameState should provide an API for manipulating cards and such without enforcing
any sort of game rules. Exceptions should only be thrown for eg. impossible actions.
The rules will be enforced by a server, or in a primitive version, the client.

What's cheapest way to get a game running so we don't have to learn network
programming? Dropbox with a pickled GameState that includes a "priority" pointer
to indicate who needs to take an action. The client polls this file for changes,
and gets user input when it has priority. This allows play via any method of
exchanging the pickled file, actually.

Cards will need a class with the following information:
 - long name (Circus Maximus)
 - short name (CM)
 - material (Stone)
 - function (Clients perform double when leading or following their role.)
 - special case for Jack

Sites will not be Cards in this sense, just counters in GameState.

Making buildings function sounds tough. Implement the hardest ones first, so
we put our framework through the ropes.

Steps to a minimal game
=======================

- client to pickle game state to/from a file -- done in client.py
- testing for whether each player has priority -- done by each client in a loop
- UI prompts that interface with game state: play/draw, which cards to move between which zones, etc. 
- legible display of information -- maybe using [curses](http://docs.python.org/2/library/curses.html)

