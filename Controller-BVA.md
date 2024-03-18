#### Feature 1:
Method: public SuccessCode clickedVertex(int vertexId)

##### BVA Step 1: describe the input and output
- Input: the vertexId/validity of vertex, controller states, player resource states
- Output: Data telling who tried to complete the action and the result of it, or an error if there is 
          synchronization issues

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: Vertex valid/vertex invalid, controller phase setup/regular play, controller state 1st Road/2nd road/1st 
         settlement/second settlement, player has enough resources/doesn't
- Output: Success, Invalid Placement, undefined, IllegalStateException

- Note: Undefined result means the Controller was in a state where we simply took no action. 
        Other "defined" results can be used to display pop-up menus and such. 
        Illegal state exception means that an impossible result occurs and indicated problems with other classes

##### BVA Step 4: Determine the test cases
- Note: These cases refer to setup
- Test case 1: 
  - Input: controllerPhase: setup, controllerState: 1st Road
  - Output: Undefined result, states are unchanged

- Test case 2: 
  - Input: controllerPhase: setup, controllerState: 2st Road
  - Output: Undefined result, states are unchanged

- Test case 3: 
  - Input: controllerPhase: setup, controllerState: 1st settlement, invalid placement 
  - Output: Invalid placement code, states are unchanged

- Test case 4: 
  - Input: controllerPhase: setup, controllerState: 1st settlement, valid placement 
  - Output: Success code, states changes to 1st Road

- Test case 5: 
  - Input: controllerPhase: setup, controllerState: 1st settlement, valid placement, game tells us player does 
          not have enough resources
  - Output: IllegalStateException("Some message about state desynconization")

- Test case 6: 
  - Input: controllerPhase: setup, controllerState: 2nd settlement, invalid 
           placement 
  - Output: Invalid placement code, states are unchanged

- Test case 7: 
  - Input: controllerPhase: setup, controllerState: 2nd settlement, valid placement 
  - Output: Success code, states changes to 2nd Road, resources should be 
            distriubted

- Test case 8: 
  - Input: controllerPhase: setup play, controllerState: 2nd settlement, valid 
           placement, game tells us player does not have enough resources
  - Output: IllegalStateException("Some message about state desynconization")

- Note: These cases refer to Regular play building settlment

- Test case 9: 
  - Input: controllerPhase: RegularPlay, controllerState: BUILD_SETTLEMENT, valid placement, player has enough resources
  - Output: Success code, states changes to regularTurn/default

- Test case 10: 
  - Input: controllerPhase: RegularPlay, controllerState: BUILD_SETTLEMENT, valid placement, player does not have enough resources 
  - Output: Not enough resources code, states are unchanged

- Test case 11: 
  - Input: controllerPhase: RegularPlay, controllerState: BUILD_SETTLEMENT, invalid placement, player has enough resourses
  - Output: invalid placement code, states are unchanged

- Test case 12: 
  - Input: controllerPhase: Regular play, controllerState: DEFAULT (essentially indicates that player is currently not attempting anything so ignore)
  - Output: Undefined result, states are unchanged

- Test case 13-16: 
  - Input: controllerPhase: RegularPlay, controllerState: Any of the states used during setup
  - Output: IllegalStateException("Some message about state desynconization")

- Note: These cases refer to Regular play upgrading settlement

- Test case 17: 
  - Input: controllerPhase: RegularPlay, controllerState: UPGRADE_SETTLEMENT, valid placement, player has enough resourses
  - Output: Success, gameState revert to DEFAULT

- Test case 18: 
  - Input: controllerPhase: RegularPlay, controllerState: UPGRADE_SETTLEMENT, valid placement, player does not have enough resourses
  - Output: notEnoughResources code, gameState stays the same

- Test case 19: 
  - Input: controllerPhase: RegularPlay, controllerState: UPGRADE_SETTLEMENT, invalid placement, player has enough resourses
  - Output: invalid placement code, gameState stays the same

- Test case 20: 
- Input: controllerPhase: RegularPlay, other states don't matter as long as we succeed and the player reached 10 points
  - Output: GameWin, states changes to default

#### Feature 2:
Method: public SuccessCode clickedRoad(int roadId)

##### BVA Step 1: describe the input and output
- Input: the roadId/validity of road, controller states
- Output: Data telling who tried to complete the action and the result of it, or an error if there is 
          synchronization issues

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: Road valid/Road invalid, controller phase setup/regular play, controller state 1st Road/2nd road/1st 
         settlement/second settlement.
- Output: Success, Invalid Placement, undefined, IllegalStateException

- Note: Undefined result means the Controller was in a state where we simply took no action. 
        Other "defined" results can be used to display pop-up menus and such. 
        Illegal state exception means that an impossible result occurs and indicated problems with other classes

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: controllerPhase: regularPlay, no other states matter
  - Output: Undefined result, states are unchanged

- Test case 2: 
  - Input: controllerPhase: setup, controllerState: 1st settlement
  - Output: Undefined result, states are unchanged

- Test case 3: 
  - Input: controllerPhase: setup, controllerState: 2st settlement
  - Output: Undefined result, states are unchanged

- Test case 4: 
  - Input: controllerPhase: setup, controllerState: 1st road, invalid placement 
  - Output: Invalid placement code, states are unchanged

- Test case 5: 
  - Input: controllerPhase: setup, controllerState: 1st road, valid placement, non-last player 
  - Output: Success code, states changes to 1st Settlement, player increments

- Test case 6: 
  - Input: controllerPhase: setup, controllerState: 1st road, valid placement, last player 
  - Output: Success code, states changes to 2st Settlement, player stays the same

- Test case 7: 
  - Input: controllerPhase: setup, controllerState: 1st road, valid placement, game tells us player does 
          not have enough resources
  - Output: IllegalStateException("Some message about state desynconization")

- Test case 8: 
  - Input: controllerPhase: setup, controllerState: 2nd road, invalid 
           placement 
  - Output: Invalid placement code, states are unchanged

- Test case 9: 
  - Input: controllerPhase: setup, controllerState: 2nd road, valid placement, non-first player
  - Output: Success code, controllerphase stays in setup, controllerstate changes to 2nd settlement, player decrements

- Test case 10: 
  - Input: controllerPhase: setup, controllerState: 2nd road, valid placement,first player
  - Output: Success code, controllerphase changes to regular play, controllerstate changes to 1st turn, player stays the same

- Test case 11: 
  - Input: controllerPhase: setup, controllerState: 2nd road, valid 
           placement, game tells us player does not have enough resources
  - Output: IllegalStateException("Some message about state resynchronization")

-NOTE: These refer to regular play

- Test case 12: 
  - Input: controllerPhase: RegularPlay, controllerState: BUILD_ROAD, valid placement, player has enough resources
  - Output: Success code, states changes to regularTurn/default

- Test case 13: 
  - Input: controllerPhase: RegularPlay, controllerState: BUILD_ROAD, valid placement, player does not have enough resources 
  - Output: Not enough resources code, states are unchanged

- Test case 14: 
  - Input: controllerPhase: RegularPlay, controllerState: BUILD_ROAD, invalid placement, player has enough resourses
  - Output: invalid placement code, states are unchanged

- Test case 15: 
  - Input: controllerPhase: Regular play, controllerState: DEFAULT (essentially indicates that player is currently not attempting anything so ignore)
  - Output: Undefined result, states are unchanged

- Test case 16-19: 
  - Input: controllerPhase: RegularPlay, controllerState: Any of the states used during setup
  - Output: IllegalStateException("Some message about state desynconization")

- Note: these refer to building a settlement during the road building card

- Test case 20: 
  - Input: controllerPhase: RegularPlay, controllerState: ROAD_BUILDING_1, valid placement, player has enough roads, no resources
  - Output: Success code, states changes to ROAD_BUILDING_2

- Test case 21: 
  - Input: controllerPhase: RegularPlay, controllerState: ROAD_BUILDING_1, invalid placement, player has enough roads
  - Output: InvalidPlacement code, state stays at ROAD_BUILDING_1

- Test case 22: 
  - Input: controllerPhase: RegularPlay, controllerState: ROAD_BUILDING_1, valid placement, player does not have enough roads
  - Output: insufficientResources code, state changes to default

- Test case 23: 
  - Input: controllerPhase: RegularPlay, controllerState: ROAD_BUILDING_2, valid placement, player has enough roads, no resources
  - Output: Success code, states changes to Default

- Test case 24: 
  - Input: controllerPhase: RegularPlay, controllerState: ROAD_BUILDING_2, invalid placement, player has enough roads
  - Output: InvalidPlacement code, states stay the same

- Test case 25: 
  - Input: controllerPhase: RegularPlay, controllerState: ROAD_BUILDING_2, valid placement, player does not have enough roads
  - Output: insufficientResources code, states changes to default

- Test case 26: 
- Input: controllerPhase: RegularPlay, other states don't matter as long as we succeed and the player reached 10 points
  - Output: GameWin, states changes to default

#### Feature 3:
Method: public SuccessCode clickedBuyDevCard()

##### BVA Step 1: describe the input and output
- Input: the state of the player whose current turn it is, phase of the game
- Output: data telling whether the transition was successful or failed, or an exception

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: player has enough resources/doesn't, devCardDeck has cards available/doesn't, gamePhase setup 
         or regular play
- Output: Success, NotEnoughResources, EmptyDevCardDeck, IllegalStateException

- Note: Illegal state exception means that an impossible result occurs and indicated problems with other classes

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: player has enough resources, devCardDeck has cards left, gamePhase: regular play
  - Output: Success

- Test case 2: 
  - Input: player does not have enough resources, devCardDeck has cards left, gamePhase: regular play
  - Output: NotEnoughResources

- Test case 3: 
  - Input: player has enough resources, devCardDeck has no cards left, gamePhase: regular play
  - Output: EmptyDevCardDeck

- Test case 4: 
  - Input: gamePhase: setup phase, other states don't matter
  - Output: IllegalStateException with message about state dysyncronization

- Test case 5: 
- Input: controllerPhase: RegularPlay, other states don't matter as long as we succeed and the player reached 10 points
  - Output: GameWin, states changes to default

#### Feature 4:
Method: public void dropResources(HashMap<Integer playerId, Resource[]>) 

##### BVA Step 1: describe the input and output
- Input: A map of players to the resources they want to drop
- Output: None if successful should parse the inputs and pass it to the game to fulfill the request, An exception if the inputs are impossible

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases, Error

##### BVA Step 3: select values along the edges
- Input: A map with valid player IDs, a map with invalid player IDs.
- Output: Arguments successfully parsed and passed to other class, IllegalArgumentException

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: playerIds valid
  - Output: arguments parsed correctly, information passed to other class

- Test case 2: 
  - Input: playerIds invalid
  - Output: Illegal argument exception with message about bad IDs

#### Feature 5:
Method: public SuccessCode moveRobber(int tileID) 

##### BVA Step 1: describe the input and output
- Input: where to move the robber to
- Output: A code representing whether the move was successful or not and the reason why

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: A tileId that is valid, one that isn't
- Output: Success, InvalidPlacement

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: tileId valid
  - Output: success

- Test case 2: 
  - Input: tileId invalid
  - Output: invalidPlacementCode

#### Feature 6:
Method: public SuccessCode robPlayer(int playerNum)

##### BVA Step 1: describe the input and output
- Input: the Id for the player to rob from, and the states of that player
- Output: A code representing whether the rob was successful or not and the reason why

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: Player Id is valid/invalid, player has enough resources/not
- Output: Success, InvalidPlacement, illegalArgumentException

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: playerId valid, player has enough resources
  - Output: success

- Test case 2: 
  - Input: playerId valid, player doesn't have enough resources
  - Output: NotEnoughResources

- Test case 3: 
  - Input: playerId invalid because it does not exists
  - Output: Illegal Argument exception with proper message

- Test case 4: 
  - Input: playerId invalid because it is the same as the current player
  - Output: Illegal Argument exception with proper message

#### Feature 7:
Method: public SuccessCode endTurn()

##### BVA Step 1: describe the input and output
- Input: the current state of the game
- Output: A success code and swtiches the state to the beginning of a turn, moves onto the next player, disables dev cards

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: gameState: Default, other
- Output: Success, Undefined, moves to next player/doesn't, changes state to begining of turn/doesn't, disables dev cards/doesn't

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: gameState: default
  - Output: success, moves to next player, changes state to begining of turn, enables dev card, adds bought dev cards to hand

- Test case 2: 
  - Input: gameState: other
  - Output: undefined, all other attributes stay the same

- Test case 3: 
- Input: gameState: default, player who's turn it becomes after this finishes has 10 points
  - Output: GameWin, states changes to default

***

#### Feature 8:
Method: `SuccessCode tradeWithPlayer(player tradePartner, resource[] giving, resource[] receiving) throws IllegalArgumentException`

##### BVA Step 1: describe the input and output
- Input: player trading with, the resources the player is trading, the resources the player is receiving
- Output: A success code or error

##### BVA Step 2: Determine the data type
- Input: Cases, Collections
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: player is a different player, player is same player, arrays are empty, single resource, or many resources. Either player may not have enough
- Output: Success, Undefined, exception 

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: different Player, one resource each
  - Output: succses, resources are traded

- Test case 2: 
  - Input: gameState: TradingPlayer, same player
  - Output: throws IllegalArgumentException (unchecked)

- Test case 3: 
  - Input: different player, both arrays are empty
  - Output: undefined, nothing changes

- Test case 4: 
  - Input:  different player, giving empty, recieveing has one
  - Output: undefined, nothing changes

- Test case 5: 
  - Input:  different player, giving has one, recieveing empty
  - Output: undefined, nothing changes

- Test case 6:
  - Input: different player, giving has one, recieveing has many but not enough
  - Output: not enough resources code, nothing changes

- Test case 7:
 - Input: different player, giving has many but not enough, recieveing has one
 - Output: not enough resources code, nothing changes

***

#### Feature 9:
Method: `SuccessCode tradeWithBank(resource giving, resource receiving)`

##### BVA Step 1: describe the input and output
- Input: the resource type the player is trading, the resource type the player is receiving
- Output: A success code

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input:  player is succsesful in trading/not succsesful
- Output: Success, Undefined

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: player and bank have enough resources
  - Output: succsess, resources are traded

- Test case 2: 
  - Input:  player or bank didnt have enough resources
  - Output: insuffient_resources code, nothing changes

#### Feature 10:
Method: `void rollDice()`

##### BVA Step 1: describe the input and output
- Input: 
  - a randomly generated number between 2 and 12
  - Players list, with players who may or may not have a settlement on the hex
- Output: an updated player list who are given resources if they have a settlement on the hex rolled, stored in the game

##### BVA Step 2: Determine the data type
- Input: 
  - die number: Cases
  - players: Collection of Pointers
- Output: Collection of Pointers

##### BVA Step 3: select values along the edges
- die number: 
  - 2,12: one settlement each
  - 3,4,5,6,8,9,10,11: two settlements each
  - 7: no resources distributed
- players:
  - One player on one hex
  - One player on each hex
  - Same player on each hex
  - two player on same hex
  - three player on same hex
- Output: Players with updated hands

##### BVA Step 4: Determine the test cases
- testRollDie_3_player1OnLumber()
- testRollDie_3_player1OnLumber_player2OnBrick
- testRollDie_2_player2OnWool()
- testRollDie_12_player3OnGrain()
- testRollDie_7_noResourcesDistributed()
- testRollDie_5_player1OnLumber_player1OnOre()
- testRollDie_5_player1OnLumber_player2OnLumber()
- testRollDie_5_player1OnBrick_player2OnBrick_player3OnBrick()

#### Feature 11:
Method: public void playMonopolyCard(Resource) 

##### BVA Step 1: describe the input and output
- Input: the type of resource to steal from all other players, and the state of the player completing the action
- Output: A success code telling whether the action was successful or if there was an error

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: Player has the card, doesn't have the card
- Output: Success, cardNotPlayAble

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: player has the card
  - Output: Success

- Test case 2: 
  - Input: player doesn't have the card
  - Output: cardNotPlayable

#### Feature 12:
Method: public void playYearOfPlenty(Resource1, resource2) 

##### BVA Step 1: describe the input and output
- Input: the two resources to get from the bank, state of current player, and bank
- Output: A success code telling whether the action was successful or if there was an error

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: Player has the card, doesn't have the card, the bank has/doesn't have enough resources
- Output: Success, Insufficient Resources, cardNotPlayable

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: player has the card, abank has enough resources
  - Output: Success

- Test case 2: 
  - Input: player doesn't have the card
  - Output: cardNotPlayable

- Test case 3: 
  - Input: player has the card but the bank does not have enough resources
  - Output: insufficient Resources

#### Feature 13:
Method: public void playKnightCard() 

##### BVA Step 1: describe the input and output
- Input: the state of the player
- Output: A success code telling whether the action was successful or if there was an error

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: Player has the card, doesn't have the card
- Output: Success, Insufficient Resources

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: player has the card
  - Output: Success

- Test case 2: 
  - Input: player doesn't have the card
  - Output: cardnotPlayable

- Test case 3: 
- Input: player gets the largest army and gains 10 points
  - Output: GameWin, states changes to default

#### Feature 14:
Method: public void distributeLargestArmyCard() 

##### BVA Step 1: describe the input and output
- Input: the current state of players and tranfership states
- Output: None but will give the largestArmyCard to whoever earns it

##### BVA Step 2: Determine the data type
- Input: Cases
- Output: Cases

##### BVA Step 3: select values along the edges
- Input: No one has an army 3 or larger, one person gets 3 knights for the first time, player ties the largest army, player overtakes the largest army
- Output: no one gets the card, player gets card, player keeps card, player loses card and other gets

##### BVA Step 4: Determine the test cases
- Test case 1: 
  - Input: No one has an army 3 or larger 
  - Output: no one gets the card

- Test case 2: 
  - Input: one person gets 3 knights for the first time
  - Output: player gets the largest army card and gains the victory points for it

- Test case 3: 
  - Input: One player has 3 knights, another player gets 3 knights
  - Output: the first player keeps the largest army card. Nothing changes

- Test case 4: 
  - Input: One player has 3 knights, another player overtakes them by getting 4
  - Output: the first player loses the largest army and the points, the second player gains it and the points
