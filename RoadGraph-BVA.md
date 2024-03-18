## Class: RoadGraph

### Feature 1:
Method: `public Road getRoad(int location)`

#### BVA Step 1: describe the input and output
Note: Road N refers to Road with locationID = N
- Input: The unique location identifier for the road
- Output: The road at that location

#### BVA Step 2: determine the data type
- Input: Cases/Interval[0, 71]
- Output: Cases

#### BVA Step 3: select values along the edges
- Input: -1(out of bounds), 0, 1, 2, . . . 71, 72(out of bounds)
- Output: Road 0, Road 1, . . . Road 71, illegalArgumentException

#### BVA Step 4: determine the test cases
- Test case 0:
  - Input: 0
  - Output: Road 0

- Test case 1:
  - Input: 1
  - Output: Road 1

- Test case N (where 2 ≤ N ≤ 71):
  - Input: N 
  - Output: Road N

- Test case 72:
  - Input: 72
  - Output: IllegalArgumentException

- Test case 73:
  - Input: -1
  - Output: IllegalArgumentException

### Feature 2:
Method: `int getLongestPath(startingRoad, player)`
Note: this is a helper method that I thought would be to test independently of its caller.

#### BVA Step 1: describe the input and output
- Input: the road piece to start the search from, and the player whose paths we should search, and the structure of the path
- Output: the length of the longest path, or an exception if the player and road are incompatible

#### BVA Step 2: determine the data type
- Input: cases
- Output: number, exception

#### BVA Step 3: select values along the edges
- Input: valid/invalid road for the player, continuous path, forked path, looped path, forked then merged, path broken by opponent
- Output: length of path (depends on structure), IllegalStateException

#### BVA Step 4: determine the test cases
- Test case 1:
  - Input: road invalid for the player, other states don't matter
  - Output: throw illegal state exception with message about invalid player/road combo

- Note: the remaining test assume valid road and player combo

- Test case 2:
  - Input: path is continuous of length 5
  - Output: 5

- Test case 3:
  - Input: path is forked. One fork is 6 long the other 4
  - Output: 6

- Test case 4:
  - Input: path loops. With total length of 7
  - Output: 7

- Test case 5:
  - Input: path forks then merge. With a total length of 8
  - Output: 8

- Test case 6:
  - Input: path is broken by opponent. It is 7 total but is blocked after 4
  - Output: 4

- Test case 7:
  - Input: path is broken by self. It is 7 total but is blocked after 4 which is ok 
  - Output: 7

- Test case 8:
  - Input: paths origin is owned by opponent
  - Output: -1

### Feature 3:
Method: `int giveLongestRoadCard()`
Note: this is the method that will be calling getLongestPath(startingRoad, player)

#### BVA Step 1: describe the input and output
- Input: the current layout of the players' roads, current state of ownership
- Output: None, but will give the longest road card to who should have it or give it to no one

#### BVA Step 2: determine the data type
- Input: cases
- Output: cases

#### BVA Step 3: select values along the edges
- Input: Nobody has a road longer that 5, single player has a road above 5, 1st player had it then 2nd ties, another player gets a larger road, 
player 1 has their road broken.
- Output: No one gets it, player claims it for the first time, player who had it keeps it, player steals it from another player

#### BVA Step 4: determine the test cases
- Test case 1:
  - Input: No one has a road of at least 5 length
  - Output: No one has the longest road card

- Test case 2:
  - Input: A single player gets a road of 5 length for the first time
  - Output: That player has the card, they also gain 2 victory points.

Note: for these cases and below we assume having the card means you also have the 2 points associated with it and losing the card mean you lose them
- Test case 3:
  - Input: 1 player has a road of 5, and a 2nd player ties that.
  - Output: Player 1 still has the card 

- Test case 4:
  - Input: 1 player has a road of 5, and a 2nd player overtakes that.
  - Output: Player 1 loses the card, player 2 gains it

- Test case 5:
  - Input: 1 player has a road of 9, 2nd player has a road of 5, 1st player gets their road broken and now has segments 6 and 3
  - Output: Player 1 still has the card 

- Test case 6:
  - Input: 1 player has a road of 6, 2nd player has a road of 5, 1st player gets their road broken and now has segments 3 and 3
  - Output: Player 1 loses the card, player 2 takes it

- Test case 7:
  - Input: 1 player has a road of 9, 2nd player has a road of 5, 1st player gets their road broken and now has segments 4 and 5
  - Output: Player 1 still has the card 

- Test case 8:
  - Input: 1 player has a road of 6, 2nd and 3rd players have a road of 5, 1st player gets their road broken and now has segments 3 and 3
  - Output: Player 1 loses the card. Nobody get it

- Test case 9:
  - Input: 1 player has a road of 6, 2nd player has a road of 3, 1st player gets their road broken and now has segments 3 and 3
  - Output: Player 1 loses the card. Nobody get it

- Test case 10:
  - Input: 1 player has a road of 6, 2nd player has a road of 6, 1st player gets their road broken and now has segments 3 and 3. Player 3 also has Road of 6 tied with player 2. No one has it but then they build more so 3rd player has a road of length 7
  - Output: player 3 gets the card




