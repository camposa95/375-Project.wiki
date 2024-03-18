#### Feature 1: 
Method: boolean addResourceCards(String resourceType, int amount)

##### BVA Step 1: describe the input and output
- Input:
  - Hand: collection of different amounts of Lumber, Brick, Wool, Wheat, and Ore
  - Bank" collection of total amount of resource cards
  - resourceType: one of the resource types that is being added to the hand
  - amount: the number of cards of type resourceType being added to the hand
- output: 
  - boolean value representing if the operation was successful or not

##### BVA Step 2: determine the data type
- Hand: Collection 
- Bank: collection
- resourceType: String
- amount: Interval[0,19]
- output: boolean

##### BVA Step 3: select values along the edges
- Hand:
  - empty hand
  - hand with 1 resource card
  - hand with 1 card of each resource card
- Bank: 
  - empty bank
  - bank has 1 of each resource left
  - bank is full
- resourceType: 
  - empty string
  - each resource type
- amount:
  - 0, 1, 19, 20
- output: true or false

##### BVA Step 4: determine the test cases
- testAddResource_emptyString_throwInvalidArgumentException
  - input: empty hand, empty string, 1 amount, full bank
  - output: throw InvalidArgumentException
- testAddResource_zeroLumber_throwInvalidArgumentException
  - input: empty hand, lumber type, 0 amount, full bank
  - output: throw InvalidArgumentException
- testAddResource_oneLumber_emptyHand_returnTrue
  - input: empty hand, lumber type, 1 amount, full bank
  - output: true
- testAddResource_twoLumber_emptyHand_returnTrue
  - input: empty hand, lumber type, 2 amount, full bank
  - output: true
- testAddResource_allLumber_emptyHand_returnTrue
  - input: empty hand, lumber type, 19 amount, full bank
  - output: true
- testAddResource_twentyLumber_emptyHand_returnFalse
  - input: empty hand, lumber type, 20 amount, full bank
  - output: false
- testAddResource_allLumber_handFullOfLumber_returnFalse
  - input: hand with 19 lumber, lumber type, 19 amount, full bank
  - output: false
- testAddResource_oneBrick_emptyHand_returnTrue
  - input: empty hand, brick type, 1 amount, full bank
  - output: true
- testAddResource_oneWool_emptyHand_returnTrue
  - input: empty hand, wool type, 1 amount, full bank
  - output: true
- testAddResource_oneWheat_emptyHand_returnTrue
  - input: empty hand, wheat type, 1 amount, full bank
  - output: true
- testAddResource_oneOre_emptyHand_returnTrue
  - input: empty hand, ore type, 1 amount, full bank
  - output: true
- testAddResource_oneLumber_handWithOneLumber_returnTrue
  - input: hand with 1 lumber, lumber type, 1 amount, full bank
  - output: true
- testAddResource_TwoLumber_OneInBank_returnFalse
  - input: empty hand, lumber type, 2 amount, 1 lumber in bank
  - output: false

#### Feature 2: 
Method: boolean removeResourceCards(String resourceType, int amount)

##### BVA Step 1: describe the input and output
- Input:
  - Hand: collection of amount of resource card types
  - amount: amount of a card to remove
  - resourceType: type of the card to be removed
- Output: boolean value representing if it was successful

##### BVA Step 2: determine the data type
- Hand: Collection 
- resourceType: String
- amount: Interval[0,19]
- output: boolean

##### BVA Step 3: select values along the edges
- Hand:
  - empty hand
  - hand with 1 resource card
  - hand with 1 card of each resource card
- resourceType: 
  - empty string
  - each resource type
- amount:
  - 0, 1, 19, 20
- output: true or false

##### BVA Step 4: determine the test cases
- testRemoveResource_EmptyHand_returnFalse
  - input: empty hand, lumber type, 1 amount
  - output: false
- testRemoveResource_OneLumber_returnTrue
  - input: hand with 1 lumber, lumber type, 1 amount
  - output: true
- testRemoveResource_OneBrick_returnTrue
  - input: hand with 1 brick, brick type, 1 amount
  - output: true
- testRemoveResource_OneWool_returnTrue
  - input: hand with 1 wool, wool type, 1 amount
  - output: true
- testRemoveResource_OneWheat_returnTrue
  - input: hand with 1 wheat, wheat type, 1 amount
  - output: true
- testRemoveResource_OneOre_returnTrue
  - input: hand with 1 ore, ore type, 1 amount
  - output: true
- testRemoveResorce_TwoLumber_returnTrue
  - input: hand with two lumber, lumber type, 1 amount
  - output: true
- testRemoveResource_EmptyString_throwIllegalArgumentException
  - input: empty hand, empty string type, 1 amount
  - output: throw illegal argument exception
- testRemoveResource_zeroAmount_throwIllegalArgumentException
  - input: empty hand, lumber type, 0 amount
  - output: throw illegal argument exception
- testRemoveResource_threeLumber_fromHandWithOneLumber_returnFalse
  - input: hand with 1 lumber, lumber type, 3 amount
  - output: false
- testRemoveResource_oneLumber_fromHandWithTwoLumber_returnTrue
  - input: hand with 2 lumber, lumber type, 1 amount
  - output: true

#### Feature 3: 
Method: int getResourceCardCount()

##### BVA Step 1: describe the input and output
- Input: 
  - Hand: collection of amount of resource card types
- Output: the amount of resource cards in the hand

##### BVA Step 2: determine the data type
- Input:
  - Hand: Collection
- Output: Interval[0,19]

##### BVA Step 3: select values along the edges
- Input: 
  - Hand:
    - empty hand
    - hand with 1 resource card
    - hand with 1 card of each resource card
    - hand with max of each resource card
- Output: 0, 1, 5, 95

##### BVA Step 4: determine the test cases
- testGetResourceCardCount_withEmptyHand_returnZero
  - input: empty hand
  - output: 0
- testGetResourceCardCount_withOneLumberHand_returnOne
  - input: hand with 1 lumber in it
  - output: 1
- testGetResourceCardCount_withOneOfEachResourceCardInHand_returnFive
  - input: hand with 1 of each resource card type in it
  - output: 5
- testGetResourceCardCount_withAllCards_return95
  - input: hand with the max amount of each resource card type in it
  - output: 95

#### Feature 4: boolean addDevelopmentCard(String type)

##### BVA Step 1: describe the input and output
- Input: 
  - Hand with an amount of each development card type
  - type of development card (that has a limit) being added to the hand
  - DevelopmentCardDeck: collection of development cards randomly shuffled and drawn from
- Output: boolean output saying whether if the card was added to the hand or not

##### BVA Step 2: determine the data type
- Hand: collection
- DevelopmentCardDeck: collection
- type: String
- output: boolean

##### BVA Step 3: select values along the edges
- Hand:
  - empty hand
  - hand with 1 development card type
  - hand with max amount of a development card
- DevelopmentCardDeck: 
  - empty deck
  - deck with 1 card
  - deck full amount of cards (25)
- type: "Knight", "Monopoly", "Year of Plenty", "Road Building", "Victory Point"

##### BVA Step 4: determine the test cases
- testAddDevelopmentCard_emptyType_throwIllegalArgumentException
  - input: empty type, empty dev card hand
  - output: throw IllegalArgumentException
- testAddDevelopmentCard_Knight_returnTrue
  - input: Knight type, empty dev card hand
  - output: true
- testAddDevelopmentCard_Monopoly_returnTrue
  - input: Monopoly type, empty dev card hand
  - output: true
- testAddDevelopmentCard_YearOfPlenty_returnTrue
  - input: Year of Plenty type, empty dev card hand
  - output: true
- testAddDevelopmentCard_RoadBuilding_returnTrue
  - input: Road Building type, empty dev card hand
  - output: true
- testAddDevelopmentCard_VictoryPoint_returnTrue
  - input: Victory Point type, empty dev card hand
  - output: true
- testAddDevelopmentCard_Knight_With14InHand_returnFalse
  - input: Knight type, 14 in hand
  - output: false
- testAddDevelopmetCard_Monopoly_With2InHand_returnFalse
  - input: Monopoly type, 2 in hand
  - output: false
- testAddDevelopmentCard_YearOfPlenty_With2InHand_returnFalse
  - input: Year Of Plenty type, 2 in hand
  - output: false
- testAddDevelopmentCard_RoadBuilding_With2InHand_returnFalse
  - input: Road Building type, 2 in hand
  - output: false
- testAddDevelopmentCard_VictoryPoint_With5InHand_returnFalse
  - input: Victory Point type, 5 in hand
  - output: false
- testAddDevelopmentCard_Knight_EmptyDeck_returnFalse
  - input: Knight type, none in hand, empty dev card deck
  - output: false
- testAddDevelopmentCard_Knight_OneCardDeck_returnTrue
  - input: Knight type, none in hand, deck has 1 dev card in it
  - return true
- testAddDevelopmentCard_Knight_FullDeck_returnTrue
  - input: Knight type, none in hand, deck is full
  - return true

#### Feature 5:
public boolean addResources(Resource[] resources)

##### BVA Step 1: describe the input and output
- Input: 
  - Hand: this
  - resources: list of resource cards being added to the Hand
- Output: boolean value representing if the operation was successful or not

##### BVA Step 2: determine the data type
- Hand: Collection
- resources: collection
- output: boolean

##### BVA Step 3: select values along the edges
- Hand: empty, 1 of each resource, full
- resources: empty, 1 size, full of one type of resource, more than 19 resources
- output: true, false

##### BVA Step 4: determine the test cases
- testAddResources_emptyResources__anyHand_returnTrue
- testAddResources_1OfEach_emptyHand_returnTrue
- testAddResources_1OfEach_fullHand_returnFalse
- testAddResources_emptyHand_20Lumber_returnFalse
- testAddResources_1Lumber1Brick_noLumber19BrickInHand_returnFalse

#### Feature 6:
Method: public boolean removeResources(Resource[] resources)

##### BVA Step 1: describe the input and output
- Input: 
  - Hand: this
  - resources: list of resource cards being removed from the Hand
- Output: boolean value representing if the operation was successful or not

##### BVA Step 2: determine the data type
- Hand: Collection
- resources: collection
- output: boolean

##### BVA Step 3: select values along the edges
- Hand: empty, 1 of each resource, full
- resources: empty, 1 size, full of one type of resource, more than 19 resources
- output: true, false

##### BVA Step 4: determine the test cases
- testRemoveResources_emptyList_returnTrue
- testRemoveResources_1OfEach_emptyHand_returnFalse
- testRemoveResources_1OfEach_fullHand_returnTrue
- testRemoveResources_19Lumber_20LumberInHand_returnFalse
- testRemoveResources_1Lumber1Brick_1LumberNoBrickInHand_returnFalse

#### Feature 6:
Method: public boolean addDevelopmentCard(DevCard card)

##### BVA Step 1: describe the input and output
- Input: 
  - the devcard being added to the hand
  - list of existing dev cards
- Output: boolean expression saying if it was successful or not

##### BVA Step 2: determine the data type
- devcard: cases
- list of existing dev cards: Collection
- output: boolean

##### BVA Step 3: select values along the edges
- devcard
  - Knight
  - YearOfPlenty
  - Monopoly
  - RoadBuilding
  - VictoryPoint
  - null
- output: true or false

##### BVA Step 4: determine the test cases
- testAddDevelopmentCard_knight_returnTrue
- testAddDevelopmentCard_yearOfPlenty_returnTrue
- testAddDevelopmentCard_monopoly_returnTrue
- testAddDevelopmentCard_roadBuilding_returnTrue
- testAddDevelopmentCard_victoryPoint_returnTrue
- testAddDevelopmentCard_null_throwIllegalArgumentException
- testAddDevelopmentCard_knight_has1Knight_returnTrue
- testAddDevelopmentCard_knight_hasMaxKnights_returnFalse
- testAddDevelopmentCard_yearOfPlenty_hasMaxYearOfPlenty_returnFalse
- testAddDevelopentCard_monopoly_hasMaxMonopoly_returnFalse
- testAddDevelopmentCard_roadBuilding_hasMaxRoadBuilding_returnFalse
- testAddDevelopmentCard_victoryPoint_hasMaxVictoryPoint_returnFalse

#### Feature 7: 
Method: public boolean removeDevelopmentCard(DevCardcard)

##### BVA Step 1: describe the input and output
- Input: 
  - the devcard being removed from the hand
  - list of existing dev cards
- Output: boolean expression saying if it was successful or not

##### BVA Step 2: determine the data type
- devcard: cases
- list of existing dev cards: Collection
- output: boolean

##### BVA Step 3: select values along the edges
- devcard
  - Knight
  - YearOfPlenty
  - Monopoly
  - RoadBuilding
  - VictoryPoint
  - null
- output: true or false

##### BVA Step 4: determine the test cases
- testRemoveDevelopmentCard_knight_returnTrue
- testRemoveDevelopmentCard_yearOfPlenty_returnTrue
- testRemoveDevelopmentCard_monopoly_returnTrue
- testRemoveDevelopmentCard_roadBuilding_returnTrue
- testRemoveDevelopmentCard_victoryPoint_returnFalse
- testRemoveDevelopmentCard_null_throwIllegalArgumentException
- testRemoveDevelopmentCard_knight_has0_returnFalse
- testRemoveDevelopmentCard_yearOfPlenty_has0_returnFalse
- testRemoveDevelopmentCard_monopoly_has0_returnFalse
- testRemoveDevelopmentCard_roadBuilding_has0_returnFalse
