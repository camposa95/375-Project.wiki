#### Feature 1:
Method: `public void placeSettlement(int vertex, Player p)`

##### BVA Step 1: describe the input and output
- Input: a vertex ID, a player trying to build at that vertex
- Output: none or exception if placement wont work

##### BVA Step 2: determine the data type
- Input: boolean, boolean
- Output: none/exception

##### BVA Step 3: select values along the edges
- Input: -1(OOB),0-53(valid), 0-53(invalid),54(OOB), a player with enough resources,a player without enough resources.
- Output: none, notEnoughResourcesException, invalidPlacementException.

##### BVA Step 4: determine the test cases
- Test case 1: 
 - I: valid vertex, player with enough resources
 - O: none, player now has vertex
- Test case 2:
 - I: valid vertex, player without enough resources
 - O: notEnoughResourcesException, player doesn't get vertex
- Test case 3:
 - I: invalid vertex, player with enough resources
 - O: invalidPlacementException, player doesn't get vertex
- Test case 4:
  - I: invlaidvertex, player without enough resources
  - O: invalidPlacementException/notEnoughResourcesException, player doesn't get vertex

***

#### Feature 2:
Method: `public void placeRoad(int road, Player p)`

##### BVA Step 1: describe the input and output
- Input: a road ID, a player trying to build that road
- Output: none or exception if placement wont work

##### BVA Step 2: determine the data type
- Input: boolean,boolean,boolean
- Output: none/exception

##### BVA Step 3: select values along the edges
- Input: -1(OOB),0-71(Valid/Invalid)and(Adjacent/NotAdjacent),72(OOB), a player with enough resources,a player without enough resources.
- Output: none, notEnoughResourcesException, invalidPlacementException.

##### BVA Step 4: determine the test cases
- Test case 1: 
 - I: valid adjacent road, player with enough resources
 - O: none, player now has road
- Test case 2:
 - I: valid adjacent road, player without enough resources
 - O: notEnoughResourcesException, player doesn't get road
- Test case 3: 
 - I:  valid non-adjacent road, player with enough resources
 - O: invalidPlacementException, player doesn't get road
- Test case 4:
 - I:  invalid non-adjacent road, player with enough resources
 - O: invalidPlacementException, player doesn't get road
- Test case 5:
 - I:  invalid adjacent road, player with enough resources
 - O: invalidPlacementException, player doesn't get road
- Test case 6:
 -I: invalid adjacent road, player without enough resources
 -O: invalidPlacementException/notEnoughResourcesException, player doesnt get road.
- Test case 7:
 -I: invalid non-adjacent road, player without enough resources
 -O: invalidPlacementException/notEnoughResourcesException, player doesnt get road.

***

#### Feature 3:
Method: `public Resource[] resourcesFromVertex(Player p,int vertex)`

##### BVA Step 1: describe the input and output
- Input: player, vertex id of last placed settlement by player
- Output: an array of Resources

##### BVA Step 2: determine the data type
- Input: cases
- Output: collection

##### BVA Step 3: select values along the edges
- Input: a player with: no vertex, vertex on 1 tile, vertex on 2 tiles, vertex on 3 tiles, the last placed vertex, a non-last placed vertex
- Output: no resources, 1 resource, 2 resources, 3 resources

##### BVA Step 4: determine the test cases
- Test case 1: 
  - I: Player with no settlements
  - O: empty array
- Test case 2:
  - I: Player with settlement on corner
  - O: corresponding resource
- Test case 3: 
  - I: Player with settlement on edge
  - O: 2 coresponding resources
- Test case 4:
  - I: Player with settlement on board
  - O: 3 coresponding resources

***

#### Feature 4:
Method: `public Resource[] resourcesFromDie(Player p,int die)`

##### BVA Step 1: describe the input and output
- Input: player, die values
- Output: an array of corresponding resources

##### BVA Step 2: determine the data type
- Input: cases
- Output: collection, exception
##### BVA Step 3: select values along the edges
- Input:
  - Player with no settlements
  - Player with 1 settlement on tile with die value equal to die
  - Player with 1 settlement on tile with die value not equal to die
  - Player with many settlements on one tile with die value equal to die
  - Player with many settlements on one tile with die value not equal to die
  - Player with many settlements on multiple tiles with die values equal to die
  - Player with many settlements on multiple tiles with die values not equal to die
  - Die value of 7
- Output: corresponding Resource[] array for each input value
#### BVA Step 4: determine the test cases
- Test case 1:
  - I: Player with no settlements, die value of 6
  - O: empty Resource[] array
- Test case 2:
  - I: Player with 1 settlement on tile with die value equal to die
  - O: Resource[] array containing the resources from the tile where the settlement is located
- Test case 3:
  - I: Player with 1 settlement on tile with die value not equal to die
  - O: empty Resource[] array
- Test case 4:
  - I: Player with many settlements on one tile with die value equal to die
  - O: Resource[] array containing the resources from the tile where the settlements are located
- Test case 5:
  - I: Player with many settlements on one tile with die value not equal to die
  - O: empty Resource[] array
- Test case 6:
  - I: Player with many settlements on multiple tiles with die values equal to die
  - O: Resource[] array containing the resources from each tile where the settlements are located
- Test case 7:
  - I: Player with many settlements on multiple tiles with die values not equal to die
  - O: empty Resource[] array
- Test case 8:
  - I: Player with every settlement with die value of 7
  - O: empty Resource[] array
***

#### Feature 5:
Method: `public void buyDevCard(Player p) throws NotEnoughResourcesException, EmptyDevCardDeckException`

##### BVA Step 1: describe the input and output
- Input: player, devcard deck
- Output: none, throws error if unsuccsesful.

##### BVA Step 2: determine the data type
- Input: cases, cases
- Output: none,exception
##### BVA Step 3: select values along the edges
- Input:
  - Player with not enough resources
  - Player with enough resources
  - Deck with cards
  - Empty Deck
- Output: 
  - corresponding Resource[] array for each input value
#### BVA Step 4: determine the test cases
- Test case 1:
  - I: Player with not enough resources, empty deck
  - O: EmptyDevCardDeckException
- Test case 2:
  - I: Player with enough resources, empty deck
  - O: EmptyDevCardDeckException
- Test case 3:
  - I: Player with not enough resources, non-empty deck
  - O: NotEnoughResourcesException
- Test case 4:
  - I: Player with enough resources, non-empty deck
  - O: none, assert player has card

*** 

#### Feature 6:
Method: `public void upgradeSettlement(Player player,int vertexId) throws InvalidPlacementException, NotEnoughResourcesException`

#### BVA Step 1: Describe the input and output
- Input: player object and vertex object
- Output: Either NotEnoughResources or InvalidLocation exception, or vertex upgraded to a city successfully
#### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases
#### BVA Step 3: Select values along the edges
- Input: vertex upgradable/not upgradeable and player can/cant afford
- Output: vertex upgraded to a city or NotEnoughResources or InvalidLocation exception
#### BVA Step 4: Determine the test cases
- Test case 1:
  - Input: vertex is not upgradable by player
  - Output: InvalidLocation exception
- Test case 2:
  - Input: vertex is upgradable by player, but player cannot afford to upgrade
  - Output: NotEnoughResources exception
- Test case 3:
  - Input: vertex is upgradable by player and player can afford to upgrade
  - Output: vertex is upgraded to a city

***

#### Feature 7:
Method: `Public void dropCards(HashMap<Player player, Resource[]>) throws IllegalArgumentException`

#### BVA Step 1: Describe the input and output
 - Input: A HashMap where keys are players and values are Resource arrays representing the cards they want to drop.
 - Output: Void (resources are removed from each player)
#### BVA Step 2: Determine the data types
 - Input: collections, cases
 - Output: none
#### BVA Step 3: Select values along the edges
 - Input: Empty hashmap,Non-empty hashmap with no drops, Non-empty hashmap with one player dropping cards, Non-empty hashmap with multiple players dropping cards, Insufficient cards
 - Output: none, illegalArgException
#### BVA Step 4: Determine the test cases
- Test case 1:
  - Input: Empty hashmap
  - Output: No action taken
- Test case 2:
  - Input: Non-empty hashmap with no players droping cards
  - Output: No action taken
- Test case 3:
  - Input: Non-empty hashmap with one player dropping one card
  - Output: None, Resource successfully removed from player
- Test case 4:
  - Input: Non-empty hashmap with multiple players dropping no cards and max cards
  - Output: None, Resource successfully removed from all players
- Test case 5:
  - Input: Non-empty hashmap with multiple players dropping cards
  - Output: None, Resources successfully removed from all players
- Test case 6:
  - Input: Insufficent Cards
  - Output: IllegalArgumentException thrown with an appropriate error message

***

#### Feature 8:
Method: `public void moveRobber(int tile) throws InvalidPlacementException`

##### BVA Step 1: describe the input and output
- Input: a tile ID where the robber will move
- Output: none or exception if placement wont work

##### BVA Step 2: determine the data type
- Input: cases
- Output: none/exception

##### BVA Step 3: select values along the edges
- Input: valid tile num without robber, valid tile num with robber, invalid tile number
- Output: none, invalidPlacementException.

##### BVA Step 4: determine the test cases
- Test case 1: 
 - I: valid tile without robber
 - O: none, robber at new vertex
- Test case 2:
 - I: valid tile with robber
 - O: invalidPlacementException
- Test case 3:
 - I: invalid tile
 - O: runtimeError since we should never have this case

***

#### Feature 9:
Method: `public void stealFromPlayer(player rober, player robbed) throws NotEnoughResourcesException`

##### BVA Step 1: describe the input and output
- Input: robbing player and robbed player
- Output: none or exception if robbed is out of resources

##### BVA Step 2: determine the data type
- Input: cases
- Output: none/exception

##### BVA Step 3: select values along the edges
- Input: robber, robbed with no cards, robbeed with one card, robbed with many cards
- Output: none, NotEnoughResourcesException

##### BVA Step 4: determine the test cases
- Test case 1: 
 - I: robbed with no cards
 - O: NotEnoughResourcesException
- Test case 2:
 - I: robbed with one card
 - O: robber gets card
- Test case 3:
 - I: robbed with many cards
 - O: robber gets a random card from robbed

***

#### Feature 10:
Method: `Public Players[] getPlayersFromTile(int tileID) throws IllegalArgumentException`

##### BVA Step 1: describe the input and output
- Input: a tile ID to get players from
- Output: array of players or exception if the tile is invalid

##### BVA Step 2: determine the data type
- Input: cases
- Output: colection/exception

##### BVA Step 3: select values along the edges
- Input: tile with no settlements, tile with one settlement, tile with many settlements from one player,
tile with two settlemetns from two players, tile with many settlements from many owners.
- Output: empty array, array with list of players who have settlements on the tile (one of each), IllegalArgumentException.

##### BVA Step 4: determine the test cases
- Test case 1: 
 - I:  tile with no settlements
 - O:  empty array
- Test case 2:
 - I: tile with one settlement
 - O: array with owner
- Test case 3:
 - I: tile with many settlements from one player
 - O: array with owner
- Test case 4:
 - I: tile with two settlements from two players
 - O: array with both owners
- Test case 5:
 - I: tile with many settlements from many owners
 - O: array with one of each owner
- Test case 6:
 -I: invalid tile
 -O: IllegalArgumentException

***

#### Feature 11:
Method: `public void playMonopoly(Player robber, Player[] playersToRob, Resource resource) throws CardNotPlayableException`

##### BVA Step 1: describe the input and output
- Input: the player playing the card, an array of players to steal from, the resource to be stolen
- Output: The state of the game board will change if the card is playable or throw an exception if it's not playable

##### BVA Step 2: determine the data type
- Input: cases, cases
- Output: none

##### BVA Step 3: select values along the edges
- Input: has/not have devcard, players with/without resources
- Output: none, cardNotPlayableException

##### BVA Step 4: determine the test cases
- Test case 1: 
 - I: player has devcard, players all have resource
 - O: none, player gets other players cards
- Test case 2: 
 - I: player doesnt have devcard, players all have no resource
 - O: CardNotPlayableException
- Test case 3: 
 - I: player has devcard,1 player has resource, the other doesnt
 - O: none, player gets other players cards

***

#### Feature 12:
Method: `playYearOfPlenty(Player player, Resource resource1, Resource resource2) throws NotEnoughResourcesException, CardNotPlayableException`

##### BVA Step 1: describe the input and output
- Input: The player, two resources to receive from the bank
- Output: None, throws NotEnoughResourcesException or CardNotPlayableException

##### BVA Step 2: determine the data type
- Input: cases, cases
- Output: none/exception

##### BVA Step 3: select values along the edges
- Input: player does/doesnt have card, bank has/doesnt have enough of each resource
- Output: none, NotEnoughResourcesException or CardNotPlayableException

##### BVA Step 4: determine the test cases
- Test case 1: 
 - I: player doesnt have card
 - O: CardNotPlayableException
- Test case 2: 
 - I: player has card, bank doesnt have either resource
 - O: NotEnoughResourcesException
- Test case 3: 
 - I: player has card, bank doesnt have first resource but has second
 - O: NotEnoughResourcesException
- Test case 4: 
 - I: player has card, bank doesnt have second resource but has first
 - O: NotEnoughResourcesException
- Test case 2: 
 - I: player has card, bank has both resources
 - O: none, player gets one of each



