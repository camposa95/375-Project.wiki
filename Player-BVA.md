#### Feature 1: 
Method: public boolean tradeResources(Player tradingPlayer, ResourceCard[] cardsGiven, ResourceCard[] cardsReceived)

##### BVA Step 1: describe the input and output
- Input: 
  - player: Reference to the second player that the current player is trading with
  - cardsGiven: list of the cards that the current player is giving to the second player
  - cardsReceived: list of the cards that the current player is receiving from the second player
- Output: boolean value representing if the trade was successful or not

##### BVA Step 2: determine the data type
- Input
  - player: Pointer
  - cardsGiven: Collection of ResourceCards
  - cardsTaken: Collection of ResourceCards
- Output: Boolean

##### BVA Step 3: select values along the edges
- player Pointer:
  - null pointer
  - pointer to different Player object
  - pointer to current Player object
- cardsGiven Collection:
  - empty collection
  - collection with one ResourceCard
  - collection with two ResourceCards
  - collection with duplicate ResourceCards
  - collection with more ResourceCards than the current Player has
- cardsReceived Collection:
  - Same as the cardsGiven collection, but for the second player
- output: true or false

##### BVA Step 4: determine the test cases
- testTradeResources_withNullPlayer_throwsNullPointerException
  - input: null Player pointer, empty cardsGiven and cardsReceived collections
  - output: NullPointerException
- testTradeResources_withPlayer_andEmptyCollections_throwsIllegalArgumentException
  - input: valid Player pointer, empty cardsGiven, cardsReceived: [Lumber]
  - output: IllegalArgumentException
- testTradeResources_withPlayer_withOneResource_returnTrue
  - input: valid Player pointer, cardsGiven: [Lumber], cardsReceived: [Brick]
  - output: true
- testTradeResources_withPlayer_withTwoResources_returnTrue
  - input: valid Player pointer, cardsGiven: [Lumber, Brick], cardsReceived: [Wheat]
  - output: true
- testTradeResources_withPlayer_withDuplicateResources_returnTrue
  - input: valid Player pointer, cardsGiven: [Lumber, Lumber], cardsReceived: [Brick]
  - output: true
- testTradeResources_withPlayer_withTooManyResources_returnFalse
  - input: valid Player with empty hand, cardsGiven: [Lumber], cardsReceived: [Brick]
  - output: false

***

#### Feature 2: 
Method: public boolean tradeWithBank(String resourceToGive, String resourceToReceive)

##### BVA Step 1: describe the input and output
- Input:
  - Player making the trade
  - The Bank: holding all the excess resource cards in the game
  - resourcesToGive: which resource type the Player is trading into the bank
  - resourceToReceive: which resource type the Bank is giving to the Player in return
- Output: boolean representing if the trade was successful

##### BVA Step 2: determine the data type
- Input:
  - Player: this (reference)
  - The Bank: reference
  - resourcesToGive: String
  - resourceToReceive: String
- Output: Boolean

##### BVA Step 3: select values along the edges
- Player:
  - Player with only base trade
  - Player with access to 3:1 trade Port
  - Player with access to specific 2:1 trade Port
- Bank:
  - null pointer
  - Pointer to the Bank object
  - empty Bank
- resourcesToGive:
  - empty string
  - valid resource type string
- reosurceToReceive:
  - empty string
  - valid resource type string
- output: true or false

##### BVA Step 4: determine the test cases
- testTrade_withNullBank_throwNullPointerException
  - input: null Bank pointer, Player with empty hand, "", ""
  - output: NullPointerException
- testTrade_withBank_validTrade_returnTrue
  - input: Bank with enough cards, Player with enough cards and base trade, "Lumber", "Brick"
  - output: true
- testTrade_withBank_withBetterPort_validTrade_returnTrue
  - input: Bank with enough cards, Player with enough cards and access to 3:1 trade, "Brick", "Lumber"
  - output: true
- testTrade_withBank_emptyType_throwIllegalArgumentException
  - input: Bank pointer, Player with empty hand, "", ""
  - output: IllegalArgumentException
- testTrade_withBank_withBrickPort_returnTrue
  - input: Bank with enough cards, Player with two Brick in hand, "Brick", "Lumber"
  - output: true
- testTrade_withEmptyBank_returnFalse
  - input: Bank with no Sheep, Player with enough cards, "Lumber", "Sheep"
  - output: false
- testTrade_withBank_notEnoughCards_returnFalse
  - input: Bank with enough cards, Player with 1 Sheep, "Sheep", "Lumber"
  - output: false

***

#### Feature 3:
Method: public boolean purchaseSettlement()

##### BVA Step 1: describe the input and output
- Input
  - Player with a Hand. Also can only have 5 settlements on the board
- Output: boolean saying if the purchase was successful

##### BVA Step 2: determine the data type
- Player: pointer
- output: boolean

##### BVA Step 3: select values along the edges
- Player:
  - has an available settlement to build X
  - has no available settlements to build X
  - can afford the settlement X
  - cannot afford the settlement X
- output: true or false

##### BVA Step 4: determine the test cases
- testPurchaseSettlement_emptyHand_returnFalse
- testPurchaseSettlement_justEnoughResources_returnTrue
- testPurchaseSettlement_missingOneResoure_returnFalse
- testPurcahseSettlement_fullHand_returnTrue
- testPurchaseSettlement_notEnoughSettlements_returnFalse

*** 

#### Feature 4: 
Method: public boolean purchaseRoad()

##### BVA Step 1: describe the input and output
- Input: 
  - Player with a Hand
- Output:
  - boolean value representing if the purchase was successful or not

##### BVA Step 2: determine the data type
- Input:
  - Player: pointer
- Output: Boolean

##### BVA Step 3: select values along the edges
- Player
  - can/cannot afford to purchase a road
  - has/does not have enough roads left in inventory
- Output: true or false

##### BVA Step 4: determine the test cases
- testPurchaseRoad_emptyHand_returnTrue
- testPurchaseRoad_JustEnoughResources_returnTrue
- testPurchaseRoad_OnlyOneLumber_returnFalse
- testPurchaseRoad_notEnoughRoads_returnFalse

*** 

#### Feature 5: 
Method: public boolean upgradeSettlementToCity()

##### BVA Step 1: describe the input and output
- Input: 
  - Player with a Hand and amount of cities they can build
- Output: boolean value saying if the upgrade from settlement to city was successful or not

##### BVA Step 2: determine the data type
- Player: pointer
- output: boolean

##### BVA Step 3: select values along the edges
- Player
  - can afford to upgrade to a city
  - cannot afford to upgrade to a city
  - has a city to place
  - does not have a city to place
- output: true or false

##### BVA Step 4: determine the test cases
- testUpgradeSettlementToCity_HasCity_CanAfford_returnTrue
  - input: Player with enough resources, 4 cities
  - output: true
- testUpgradeSettlementToCity_HasCity_CannotAfford_returnFalse
  - input: Player with empty hand, 4 cities
  - output: false
- testUpgradeSettlementToCity_HasNoCities_CanAfford_returnFalse
  - input: Player with enough resources, 0 cities
  - output: false
- testUpgradeSettlementToCity_HasNoCities_CannotAfford_returnFalse
  - input: Player with empty hand, 0 resources
  - output: false

***

#### Feature 6: 
Method: public boolean purchaseDevelopmentCard(DevCard boughtDevCard)

##### BVA Step 1: describe the input and output
- Input:
  - Player with a Hand
  - DevCard to be purchased - either Knight, Year of Plenty, Monopoly, Road Building, or Victory Point
- Output: boolean saying if the purchase was successfully added to the Player's hand or not

##### BVA Step 2: determine the data type
- Input: 
  - Player - pointer
  - DevCard: Cases
- Output: boolean

##### BVA Step 3: select values along the edges
- Player:
  - can afford a development card
  - cannot afford a development card
- DevCard
  - Knight
  - YearOfPlenty
  - RoadBuilding
  - Monopoly
  - VictoryPoint
  - null
- output: true or false

##### BVA Step 4: determine the test cases
- testPurchaseDevCard_nullCard_throwIllegalArgumentException
- testPurchaseDevCard_Knight_canAfford_returnTrue
- testPurchaseDevCard_Knight_cannotAfford_returnFalse
- testPurchaseDevCard_YearOfPlenty_canAfford_returnTrue
- testPurchaseDevCard_YearOfPlenty_cannotAfford_returnFalse
- testPurcahseDevCard_RoadBuilding_canAfford_returnTrue
- testPurchaseDevCard_RoadBuilding_cannotAfford_returnFalse
- testPurchaseDevCard_Monopoly_canAfford_returnTrue
- testPurchaseDevCard_Monopoly_cannotAfford_returnFalse
- testPurchaseDevCard_VictoryPoint_canAfford_returnTrue
- testPurchaseDevCard_VictoryPoint_cannotAfford_returnFalse
- testPurchaseDevCard_knight_full_returnFalse
- testPurchaseDevCard_yearOfPlenty_full_returnFalse
- testPurcahseDevCard_roadBuilding_full_returnFalse
- testPurchaseDevCard_monopoly_full_returnFalse
- testPurchaseDevCard_victoryPoint_full_returnFalse

***

#### Feature 7: 
Method: public boolean canPlayDevelopmentCard(DevCard card)

##### BVA Step 1: describe the input and output
- Input:
  - Player with a Hand (with dev cards)
  - Dev card being played
  - playedDevCard: flag in Player that determines if a player has played a dev card yet during the current turn
- Output: boolean flag saying if the removal was successful or not

##### BVA Step 2: determine the data type
- Player: pointer
- Dev card: cases
- playedDevCard: boolean
- output: boolean

##### BVA Step 3: select values along the edges
- Player Hand:
  - Has the dev card being played
  - does not have the dev card being played
- DevCard
  - Knight
  - YearOfPlenty
  - RoadBuilding
  - Monopoly
  - VictoryPoint
  - null
- playedDevCard: true or false
- output: true or false

##### BVA Step 4: determine the test cases
- testCanPlayDevelopmentCard_hasPlayedDevCard_returnFalse
- testCanPlayDevelopmentCard_nullCard_throwIllegalArgumentException
- testCanPlayDevelopmentCard_knight_returnTrue
- testCanPlayDevelopmentCard_yearOfPlenty_returnTrue
- testCanPlayDevelopmentCard_roadBuilding_returnTrue
- testCanPlayDevelopmentCard_monopoly_returnTrue
- testCanPlayDevelopmentCard_victoryPoint_returnFalse
- testCanPlayDevelopmentCard_knight_noKnightInHand_returnFalse
- testCanPlayDevelopmentCard_yearOfPlenty_noYOPInHand_returnFalse
- testCanPlayDevelopmentCard_roadBuilding_noRBInHand_returnFalse
- testCanPlayDevelopmentCard_monopoly_noMonopolyInHand_returnFalse