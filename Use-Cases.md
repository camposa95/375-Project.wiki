# Use Cases
## On Start Use Cases:
### UC: The player starts the game.

Actor: Player <br>

Description: A player starts the catan game <br>

Basic Flow: <br>
* 1. System displays game main menu
* 2. Player selects "play"
* 3. System displays gamemode selection screen
* 4. Player selects gamemode (Beginner/Advanced)
* 5. System generates new game based on selected gamemode

Alternate Flow: <br>
* 1. Player selects "exit"
* 2. Software terminates

Exceptions:<br>
Preconditions:<br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>



## Game Setup Use Cases:
### UC: The player selects the "Beginner" gamemode.

Actor: Player <br>

Description: A player starts with the Beginner gamemode <br>

Basic Flow: <br>
* 1. System generates a new game board with Beginner settings
* 2. The first Player begins their turn

Alternate Flow: <br>
* 1. Player selects "exit"
* 2. Software terminates

Exceptions:<br>
Preconditions:<br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>

### UC: The player selects "Advanced Gamemode"
Actor: Player <br>

Description: The player selects the advanced gamemode to set up the game<br>

Basic Flow: <br>
* 1. The system shows the game set up screen
* 2. The system generates a random map for the game
* 3. The system prompts the player for their color and starting position
* 4. The player selects color and starting position of first settlement and first road
* 5. Steps 3-4 repeat for all players 
* 6. The player selects the location of their second settlement and road
* 7. Step 6 repeats for all players
* 8. The system starts the game with the selected settings

Alternate Flow: <br>
* 1. Player selects and already occupied or otherwise invalid location for a settlement or road
* 2. Systems prompts the player to select a different location

Exceptions:<br>
Preconditions:<br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>


## Board Setup Use Cases
## Gameplay Use Cases:

### UC6: Player rolls Dice

Actor: Player <br>

Description: The player rolls the two dice at the beginning of their turn <br>

Basic Flow: <br>
* 1. The Player selects the Roll Dice option
* 2. The system generates a random number between 2-12 and displays it to the user
* 3. The system detects which resource spaces have the rolled number and distributes resources to players

Alternate Flow: <br>
Step 3: System randomly generates a 7 <br>
* a. The player drops half of their resource cards in their hand (if they have more than resource 7 cards)
* b. The player must move the robber to a new resource space
* c. The player chooses to steal a random resource card from another player who has a settlement built on the new space
* d. End of flow

Exceptions:<br>
Preconditions:<br>
* It is the player's turn

Postconditions:<br>
* The player adds the distributed resource cards into their hand

System or subsystem:<br>
Other Stakeholders:<br>
* All other players, who also gain resources in the same manner.

Special Requirements:<br>

### UC7: Player builds a settlement

Actor: Player <br>

Basic Flow: <br>
* 1. Player selects the Build Settlement option
* 2. System shows the prompt to allow the player to select where they want to build the settlement.
* 3. Player selects an intersection to build the settlement at
* 4. System collects one Wood, one Brick, one Sheep, and one Wheat from the player
* 5. System places the settlement on the selected space

Alternate Flow: <br>
Step 1. Player does not have enough resources to build a settlement
* a. System prompts the player with a message that tells them they cannot afford a settlement.
* b. End of flow.

Exceptions:<br>
Preconditions:<br>
* a. The player has settlements left in their inventory to build

Postcondition:<br>
* a. The player gains a Victory Point.
* b. If the player reaches 10 points, the game ends

System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>
* a. System does not allow the player to place settlements in invalid spaces, following the Distance rule (all settlements must be 2 intersections away from each other).

### UC8: Player builds a road

Actor: Player <br>

Basic Flow: <br>
* 1. Player selects the Build Road option
* 2. System shows the prompt to allow the player to select where they want to build the road.
* 3. Player selects an edge to build the road on
* 4. System collects one Wood and one Brick from the player
* 5. System places the road on the selected edge

Alternate Flow:<br>
Step 1. Player does not have enough resources to build a road
* a. System prompts the player with a message that tells them they cannot afford a road.
* b. End of flow.

Step 5. Player builds enough roads to collect the Longest Road card
* a. System moves the longest road card into the player's inventory
* b. The player gains 2 victory points.
* c. If the player reaches 10 or more Victory Points, the game ends.

Exceptions:<br>
Preconditions:<br>
* a. The player has roads left in their inventory to build

Postcondition:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>
* a. System does not allow the player to place settlements in invalid spaces, following the Distance rule (all settlements must be 2 intersections away from each other).

### UC9: Player upgrades a settlement to a city

Actor: Player<br>

Basic Flow:<br>
* 1. Player selects the Build City option
* 2. System shows the prompt to allow the player to select which settlement they want to upgrade to a city
* 3. Player selects a settlement to upgrade
* 4. System collects three Ore and two Wheat from the player
* 5. System upgrades the settlement to a city

Alternate Flow:<br>
Step 1. Player does not have enough resources to build a city
* a. System prompts the player with a message that tells them they cannot afford a city.
* b. End of flow.

Exceptions:<br>
Preconditions:<br>
* a. The player has settlements left in their inventory to build

Postcondition:<br>
* a. The player gains a Victory Point.
* b. If the player reaches or exceeds 10 victory points, the game ends.

System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>

### UC10: The Player trades resources with other players or the bank to acquire new resources.

Actor: Player <br>

Description: The Player wants to trade their resources with other players or the bank to acquire new resources.<br>

Basic Flow: <br>
* 1. The Player selects the "Trade" option while it's their turn and they have resource cards.
* 2. The System shows the Trade window
* 3. The Player selects the resource they want to trade.
* 4. The Player selects a different resource that they want to receive.
* 5. The Player selects a vaild player they want to trade with or the bank.
* 6. The Player proposes the trade.
* 7. The system shows a conformation window.
* 8. The other player or the bank accepts or declines the trade.
* 9. The trade is accepted, the resources are exchanged and added to each player's inventory.
* 10. The system closes the trade window.

Alternate Flow: <br>
* 9. The other player or the bank does not accept the trade.
* 10. The system notifies the Player that the trade has been declined.
* 11. The system returns the Player to the trade window.

Exceptions:<br>
Preconditions:<br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>


### UC11: The Player purchases a development card from the deck.

Actor: Player <br>

Description: The Player purchases a development card from the deck using a combination of resources. <br>

Basic Flow: <br>
* 1. The Player selects the "Buy Development Card" option.
* 2. The system verifies that The Player has the required resources (1 wheat, 1 ore, and 1 sheep) to purchase the card.
* 3. The system removes the resources from The Player's inventory and adds a development card to their hand.
* 4. The Player ends their turn.

Alternate Flow: <br>
* 2. If The Player does not have the required resources to purchase the development card, the game system displays an error message and the purchase cannot be made.
* 3. If there are no more development cards available in the deck, the game system displays an error message and The Player cannot purchase a development card.

Exceptions: <br>
Preconditions: <br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>


### UC12: The Player uses a knight development card to move the robber to a new location on the board and steal a resource from an opponent.

Actor: Player <br>

Description: The player uses a knight development card to move the robber to a new location on the board and steal a resource from an opponent. <br>

Basic Flow: <br>
* 1. The player selects the option to use the knight development card.
* 2. The system prompts the player to select a terrain hexagon on the board where they want to move the robber to.
* 3. The player selects a terrain hexagon on the board where they want to move the robber to.
* 4. The system moves the robber to the selected hexagon and prompts the player to select an opponent to steal a resource from.
* 5. The player selects an opponent to steal a resource from.
* 6. The system randomly selects a resource from the opponent's hand and gives it to the player.
* 7. The system displays a confirmation message to the player that the move and resource acquisition was successful.
* 8. The player ends their turn.


Alternate Flow: <br>
* 4a. If no opponent has a settlement or city adjacent to the hexagon where the robber is moved, the player is prompted to select another hexagon to move the robber to.
* 5a. If the selected opponent has no resources in their hand, the player is informed and the turn ends.

Exceptions: <br>
Preconditions: <br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>

### UC13: The Player uses a monopoly development card to collect all of a specific resource from other players.

Actor: Player <br>

Description: The player uses a monopoly development card to collect all of a specific resource from other players. <br>

Basic Flow: <br>
* 1. The Player selects to use a "Monopoly" development card from their hand.
* 2. The System prompts the player to select a resource.
* 3. The Player selects the type of resource they want to receive.
* 4. The System adds the collected resource cards to the player's hand and removes them from the other players.
* 5. The Player Ends their turn.

Alternate Flow: <br>
* 4. System displays a message informing the player that no one has any of the specified resource.
* 5. System closes monopoly prompt.

Exceptions: <br>
Preconditions: <br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>

### UC: Player uses a year of plenty development card to draw two resources from the bank.

Actor: Player <br>

Description: The player uses a Year of Plenty development card to draw two resources from the bank. <br>

Basic Flow: <br>
* 1. The player selects to play the "Year of Plenty" development card from their hand.
* 2. The system responds with a prompt to select two resources.
* 3. The player selects the two resources they wish to draw from the bank.
* 4. The system adds the cards to the player's hand and removes them from the bank.
* 5. The player ends their turn.

Alternate Flow: <br>
* 2. If there are not enough resources of the selected types in the bank, the player only receives the available amount of each resource
* 3. If there are no resources of the selected types in the bank, the player receives no resources.

Exceptions: <br>
Preconditions: <br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>

### UC15: The Player uses a road building development card to build two roads for free.

Actor: Player<br>

Description: The player uses a road building development card to build two roads for free.<br>

Basic Flow:<br>
* 1. The player selects to play road building development card from their hand.
* 2. The system prompts the player to select two valid locations to build their roads.
* 3. The player selects two locations on the board where they want to build roads.
* 4. The system updates the board to reflect the changes and closes the prompt.
* 5. The player ends their turn.

Alternate Flow:<br>
* 3 If the player is unable to place roads due to other players roads the card is used and their turn ends.

Exceptions: <br>
Preconditions: <br>
Postconditions:<br>
System or subsystem:<br>
Other Stakeholders:<br>
Special Requirements:<br>