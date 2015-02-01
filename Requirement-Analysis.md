# Scenarios and Use Cases
All these information are available on the Professors [Web Page](http://alcor.concordia.ca/~smw/soen6441/project/index.html#build1).


# Functional Requirement

1. General game status (including at least the number of players and which player's turn is currently in effect; feel free to include other items you consider useful).
2. How much money is available in the bank (just the total amount; we don't care about the denominations).
3. The collection of seven Personality cards (for this build, just store the names of the cards as taken from the Player Aid card – you should think about how to represent and use the winning conditions on each card, but that won't actually be required until a future build).
4. The collection of Player cards, which consists of 48 green-bordered cards, which are used at the beginning of the game 53 brown-bordered cards, which are used only after all of the green-bordered cards have been dealt in a later build each card will have a name and a set of associated actions; for now, just give each card one of the two colours (green or brown, as described above) and an arbitrary name.
5. The current status of the game board, which contains 12 areas, each with a predetermined name, number, and building cost; each area may be empty or may be occupied by any combination of the following: one or more minion pieces at most one trouble marker at most one building one or more demon pieces one or more troll pieces.
6. the current status of each player; this includes the colour of the player's pieces the number of minion pieces and building pieces the player holds (i.e., the ones not currently on the board) the amount of money the player currently holds (don't bother with counting $1 and $5 denominations, just keep track of the total amount) which Personality card the player holds which City Area cards the player currently holds which Player cards the player currently holds (this should be some form of index into the the data structure which actually describes the deck of available cards).
