# Features
## Setup Features:
* F1: Ability to make a Game Board.
  * An array of Hexagonal board pieces, each having a resource type and number associated with them
  * Ports along the outside of the board
  * One desert space with no number or resource type associated with it
* F2: Ability to create a Development Card deck.
* F3: Ability for each player to have a hand of resource cards.
* F4: Require the players to place down 2x (1 settlement, 1 road) during a set-up phase, the first set in player, the second set in reverse play order.

## Features for actions per Player Turn
* F5: Ability for the Player to roll the dice, and all players to collect resources from spaces with the number on the dice
* F6: Ability for a Player to build settlements, and collect a Victory Point for each, during their turn.
  * Requires the player to spend a Wood, Brick, Sheep, and Wheat card to build each.
  * Settlements must be built on the intersection of multiple spaces, and cannot be built directly next to another settlement (settlements must be two intersections apart.)
* F7: Ability for a Player to build roads, stemming from their existing roads, during their turn.
  * Requires the player to spend a Wood and Brick card to build each.
  * Roads must be built on connecting edges between spaces (or an edge with the sea).
* F8: Ability for a Player to upgrade a settlement to a city during their turn.
  * Requires the player to spend three Ore and two Wheat to upgrade each.
* F9: Ability for a Player to trade resources with another player during their turn.
* F10: Ability for a Player to purchase a Development Card during their turn.
  * Requires a Sheep, and Wheat, and an Ore to purchase each
* F11: Ability for a Player to play one Development Card from their hand during their turn.

## Other Trading Features
* F12: Ability for a player to trade resources with the bank during their turn.
* F13: Unlock better trades with the bank for Players with settlements built on ports.

## Robber
* F14: Require all players to discard half of their hand (round down) when any player rolls a 7 during their turn.
* F15: Ability for the Player to move the robber to a new space and collect a random resource from any player on the new space, when the player rolls a 7.

## Development Cards
* F16: Knight Development Card: Allows the player with the card to move the Robber to any other space, and steal a resource card from one of the players with a settlement on that space, when they play this card during their turn.
* F17: Victory Point Development Card: Allow the player to secretly collect a Victory Point for each of these cards they hold.
### Green-framed Development Cards
* F18: Road Building Development Card: Allow the player to build two roads for free when they play this card during their turn.
* F19: Year of Plenty Development Card: Allow the player to draw any two resources from the bank for free when they play this card during their turn.
* F20: Monopoly Development Card: Allow the player to claim all resources of a single type from the hands of all other players, when they play this card during their turn.

## Victory Points
* F21: Ability for a Player to collect 2 Victory Points for having the Longest Road, longer than 5 road pieces.
  * Another player can steal these points if they build a longer road.
* F22: Ability for a Player to collect 2 Victory Points for having the Largest Army, larger than 3 Knight cards.
  * Another player can steal these points if they accrue a larger army.
* F23: Track player points for various moves.
  * One point for each settlement built
  * Two points for each city built
  * One point for each victory point cards in hand
  * Two points for either Largest Army or Longest Road
* F24: Detect the end of the game
  * Occurs when a player reaches 10+ Victory Points

## Additional Features:
* F25: Ability to save and load game progress on local device
* F26: Pause screen with variety of controls
  * Save progress at current point
  * Change language
  * Change images
  * Different save slots
  * Main menu
  * Exit
* F27: Ability to undo (go back a turn) and redo (go forward to a previously undone turn)
* F28: Ability for players to take loans from the bank
  * Any resource(s) combination up to 3
  * Number borrowed + 1 payback in 5 turns, if a player doesn't have enough resources the bank will claim them as they are acquired
  * 1 loan per person at a time, and it must be paid off before a new one is taken out
* F29: Weather Event upon rolling 12 modified resource yield
  * Can apply to the roller or all players
  * Can disable or double resource production
  * Applies to one resource type
  * Wears off after 5 turns
  * Players can have multiple events active at once but only one per resource type. 
* F30: District Add-ons for settlements 
  * One for each resource type, each have different material costs
  * Gives a +3 bonus to one resource depending on which district built
  * Only one district allowed per settlement, and once built it cannot be changed
  * Can only build on settlements, but effects carry over to city when settlement is upgraded
* F31: GUI image upload
  * Can upload a folder of images that are used by the system for the various assets in the game
  * Must follow naming convention specified in user guide
  * User can upload new folders or select from already-uploaded ones
  * User only uploads the images they want replaced, any images not found in folder use default assets
  * The game saves which folder was selected for each slot and will reload the chosen assets automatically
  * Can change the folder during the game on the pause screen
