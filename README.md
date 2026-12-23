# Nickle

Nickle is an unlimited four-letter word ladder game. Change one letter at a time to turn the starting word into NICK. Every move must be an accepted word; try to reach the goal in as few moves as possible.

## Play locally

Open `index.html` in a modern web browser. The game runs locally and does not need an internet connection, account, or installation.

Type a four-letter word and press Enter or Play. Use Undo to take back a move, Hint for the next step on a shortest route, or the circular arrows beside Par for a new puzzle. After winning, press Enter for another game.

Par is the shortest route through the game's accepted word list. Starting words are drawn from a smaller familiar-word list, must be connected to NICK, and never end in `-ICK`.

## Word list

The bundled word bank is derived from Wordnik's word list and checked against the SCOWL US and British spelling lists. `WORD-AUDIT.txt` documents the filtering and its limitations; `WORDLIST-LICENSE.txt` contains the source notices.
