## Class: Vertex

### Feature 1:
Method: `public Vertex[] getAdjacentVertexes()`

#### BVA Step 1: describe the input and output
Note: Vertex N refers to Vertex with uniqueId = N.
- Input: The Vertex, the initialization state of the graph
- Output: An array of Vertexes that it is adjacent to, or an error to indicate the graph is not initialized correctly

#### BVA Step 2: determine the data type
- Input: Cases
- Output: No applicable type because content of returned array depends on the unique Vertex used, Exception

#### BVA Step 3: select values along the edges
- Input: Vertex 0, Vertex 1, . . . Vertex 53
- Output: specific array contents will be hard-coded to the Vertex, but it will have the following properties:
  - Maximum of 3 elements with array.length = number of adjacent Vertexes
  - Vertexes will be listed in order of lowest ID to highest ID, RuntimeException

#### BVA Step 4: determine the test cases
- Note: We must test every case individually which means lots of test cases with hard-coded expected values because the Vertexes are hard-coded
- Also Note: Tests 0-53 assume correct initialization, later cases test the initialization properties
- Test case 0:
  - Input: Vertex 0 
  - Output: [Vertex 1, Vertex 8]

- Test case N (where N in (1, 3, 5)):
  - Input: Vertex N 
  - Output: [Vertex N-1, Vertex N+1]

- Test case N (where N in (2, 4)):
  - Input: Vertex N 
  - Output: [Vertex N-1, Vertex N+1, Vertex N+8]

- Test case 6:
  - Input: Vertex 6 
  - Output: [Vertex 5, Vertex 14]

- Test case 7:
  - Input: Vertex 7 
  - Output: [Vertex 8, Vertex 17]

- Test case N (where N in (8, 10, 12, 14)):
  - Input: Vertex N 
  - Output: [Vertex N-8, Vertex N-1, Vertex N+1]

- Test case N (where N in (9, 11, 13)):
  - Input: Vertex N 
  - Output: [Vertex N-1, Vertex N+1, Vertex N+10]

- Test case 15:
  - Input: Vertex 15 
  - Output: [Vertex 14, Vertex 25]

- Test case 16:
  - Input: Vertex 16 
  - Output: [Vertex 17, Vertex 27]

- Test case N (where N in (17, 19, 21, 23, 25)):
  - Input: Vertex N 
  - Output: [Vertex N-10, Vertex N-1, Vertex N+1]

- Test case N (where N in (18, 20, 22, 24)):
  - Input: Vertex N 
  - Output: [Vertex N-1, Vertex N+1, Vertex N+11]

- Test case 26:
  - Input: Vertex 26 
  - Output: [Vertex 25, Vertex 37]

- Test case 27:
  - Input: Vertex 27 
  - Output: [Vertex 16, Vertex 28]

- Test case N (where N in (28, 30, 32, 34, 36)):
  - Input: Vertex N 
  - Output: [Vertex N-1, Vertex N+1, Vertex N+10]

- Test case N (where N in (29, 31, 33, 35)):
  - Input: Vertex N 
  - Output: [Vertex N-11, Vertex N-1, Vertex N+1]

- Test case 37:
  - Input: Vertex 37 
  - Output: [Vertex 26, Vertex 36]

- Test case 38:
  - Input: Vertex 38
  - Output: [Vertex 28, Vertex 39]

- Test case N (where N in (39, 41, 43, 45)):
  - Input: Vertex N 
  - Output: [Vertex N-1, Vertex N+1, Vertex N+8]

- Test case N (where N in (40, 42, 44)):
  - Input: Vertex N 
  - Output: [Vertex N-10, Vertex N-1, Vertex N+1]

- Test case 46:
  - Input: Vertex 46 
  - Output: [Vertex 36, Vertex 45]

- Test case 47:
  - Input: Vertex 47 
  - Output: [Vertex 39, Vertex 48]

- Test case N (where N in (48, 50, 52)):
  - Input: Vertex N 
  - Output: [Vertex N-1, Vertex N+1]

- Test case N (where N in (49, 51)):
  - Input: Vertex N 
  - Output: [Vertex N-8, Vertex N-1, Vertex N+1]

- Test case 53:
  - Input: Vertex 53 
  - Output: [Vertex 45, Vertex 52]

- Test case 54:
  - Input: Incorrect filepath for initialization file
  - Output: runtimeException with appropriate message

- Test case 55:
  - Input: Initialization is never done
  - Output: runtimeException with appropriate message

### Feature 2:
Method: `public Road[] getAdjacentRoads()`

#### BVA Step 1: describe the input and output
Note: Vertex N refers to Vertex with uniqueId = N.
- Input: The Vertex, initialization state of the graph
- Output: An array of Roads that it is adjacent to, or an error to indicate incorrect initialization

#### BVA Step 2: determine the data type
- Input: Cases
- Output: No applicable type because content of returned array depends on the unique Vertex used, Exception

#### BVA Step 3: select values along the edges
- Input: Vertex 0, Vertex 1, . . . Vertex 53, correctlyInitialized, incorrectlyInitialized
- Output: specific array contents will be hard-coded to the Vertex, but it will have the following properties:
  - Maximum of 3 elements array.length = number of adjacent Roads
  - Roads will be listed in order of lowest ID to highest ID, RuntimeException

#### BVA Step 4: determine the test cases
- Note: We must test every case individually which means lots of test cases with hard-coded expected values because the Vertexes are hard-coded
- Also Note: for test cases 0-53 we assume the graph is correctly initialized, later cases test initialization.
- Test case 0:
  - Input: Vertex 0 
  - Output: [Road 0, Road 6]

- Test case N (where N in (1, 3, 5)):
  - Input: Vertex N 
  - Output: [Road N-1, Road N]

- Test case N (where N in (2, 4)):
  - Input: Vertex N 
  - Output: [Road N-1, Road N, Road N+(5-i)]

- Test case 6:
  - Input: Vertex 6 
  - Output: [Road 5, Road 9]

- Test case 7:
  - Input: Vertex 7 
  - Output: [Road 10, Road 18]

- Test case N (where N in (8, 10, 12, 14)):
  - Input: Vertex N 
  - Output: [Road N-(2+i), Road N+2, Road N+3]

- Test case N (where N in (9, 11, 13)):
  - Input: Vertex N 
  - Output: [Road N+2, Road N+3, Road N+(10-i)]

- Test case 15:
  - Input: Vertex 15
  - Output: [Road 17, Road 22]

- Test case 16:
  - Input: Vertex 16
  - Output: [Road 23, Road 33]

- Test case N (where N in (17, 19, 21, 23, 25)):
  - Input: Vertex N 
  - Output: [Road N+(1-i), Road N+6, Road N+7]

- Test case N (where N in (18, 20, 22, 24)):
  - Input: Vertex N 
  - Output: [Road N+6, Road N+7, Road N+(16-i)]

- Test case 26:
  - Input: Vertex 26
  - Output: [Road 32, Road 38]

- Test case 27:
  - Input: Vertex 27
  - Output: [Road 33, Road 39]

- Test case N (where N in (28, 30, 32, 34, 36)):
  - Input: Vertex N 
  - Output: [Road N+11, Road N+12, Road N+(21-i)]

- Test case N (where N in (29, 31, 33, 35)):
  - Input: Vertex N 
  - Output: [Road N+(5-i), Road N+11, Road N+12]

- Test case 37:
  - Input: Vertex 37
  - Output: [Road 38, Road 48]

- Test case 38:
  - Input: Vertex 38
  - Output: [Road 49, Road 54]

- Test case N (where N in (39, 41, 43, 45)):
  - Input: Vertex N 
  - Output: [Road N+15, Road N+16, Road N+(23-i)]

- Test case N (where N in (40, 42, 44)):
  - Input: Vertex N 
  - Output: [Road N+(10-i), Road N+15, Road N+16]

- Test case 46:
  - Input: Vertex 46
  - Output: [Road 53, Road 61]

- Test case 47:
  - Input: Vertex 47
  - Output: [Road 62, Road 66]

- Test case N (where N in (48, 50, 52)):
  - Input: Vertex N 
  - Output: [Road N+18, Road N+19]

- Test case N (where N in (49, 51)):
  - Input: Vertex N 
  - Output: [Road N+(14-i), Road N+18, Road+19]

- Test case 53:
  - Input: Vertex 53
  - Output: [Road 65, Road 71]

- Test case 54:
  - Input: Incorrect filepath for initialization file
  - Output: runtimeException with appropriate message

- Test case 55:
  - Input: Initialization is never done
  - Output: runtimeException with appropriate message

### Feature 3:
Method: `public boolean hasPort()`

#### BVA Step 1: describe the input and output
Note: Vertex N refers to Vertex with uniqueId = N.
- Input: The Vertex, the initialization state of the graph
- Output: A true or false answer about whether or not a Port is adjacent to the Vertex, or an error on incorrect initialization

#### BVA Step 2: determine the data type
- Input: Cases
- Output: Boolean, Exception

#### BVA Step 3: select values along the edges
- Input: Vertex 0, Vertex 1, . . . Vertex 53
- Output: true, false, RuntimeException

#### BVA Step 4: determine the test cases
Test case N (where N in (0, 1, 3, 4, 14, 15, 26, 37, 46, 45,
                         51, 50, 48, 47, 38, 28, 17, 7)):
  - Input: Vertex N, valid initialization
  - Output: true

Test case N (where N in [0, 53] and not in
    (0, 1, 3, 4, 14, 15, 26, 37, 46, 45,
     51, 50, 48, 47, 38, 28, 17, 7)):
  - Input: Vertex N, invalid initialization
  - Output: false

- Test case 54:
  - Input: Incorrect filepath for initialization file
  - Output: runtimeException with appropriate message

- Test case 55:
  - Input: Initialization is never done
  - Output: runtimeException with appropriate message

### Feature 4:
Method: `public boolean hasAdjacentPort()`

#### BVA Step 1: describe the input and output
Note: Vertex N refers to Vertex with uniqueId = N.
      and Port N refers to Port with uniqueId = N.
- Input: The Vertex, initialization state of the graph
- Output: The specific Port adjacent to this Vertex if one exists, otherwise an error

#### BVA Step 2: determine the data type
- Input: Cases
- Output: Cases

#### BVA Step 3: select values along the edges
- Input: Vertex 0, Vertex 1, . . . Vertex 53, initialized correctly, invalid initialization
- Output: Specific port will be hard coded to the vertex, NullPointerException, runtimeException

#### BVA Step 4: determine the test cases
-Note: test cases0-53 assume correct initialization, later cases test initialization
Test case N (where N in (0, 1)):
  - Input: Vertex N 
  - Output: Port 0

Test case N (where N in (3, 4)):
  - Input: Vertex N 
  - Output: Port 1

Test case N (where N in (14, 15)):
  - Input: Vertex N 
  - Output: Port 2

Test case N (where N in (26, 37)):
  - Input: Vertex N 
  - Output: Port 3

Test case N (where N in (46, 45)):
  - Input: Vertex N 
  - Output: Port 4

Test case N (where N in (51, 50)):
  - Input: Vertex N 
  - Output: Port 5

Test case N (where N in (48, 47)):
  - Input: Vertex N 
  - Output: Port 6

Test case N (where N in (38, 28)):
  - Input: Vertex N 
  - Output: Port 7

Test case N (where N in (17, 7)):
  - Input: Vertex N 
  - Output: Port 8

Test case N (where N in [0, 53] and not in
    (0, 1, 3, 4, 14, 15, 26, 37, 46, 45,
     51, 50, 48, 47, 38, 28, 17, 7)):
  - Input: Vertex N 
  - Output: NullPointerException

- Test case 54:
  - Input: Incorrect filepath for initialization file
  - Output: runtimeException with appropriate message

- Test case 55:
  - Input: Initialization is never done
  - Output: runtimeException with appropriate message

### Feature 5:
Method: `public Boolean isBuildable()`

#### BVA Step 1: describe the input and output
- Input: vertexes current adjacency state
- Output: A yes or no answer on whether or not you can build a city on the Vertex

#### BVA Step 2: determine the data type
- Input: Cases
- Output: True, False

#### BVA Step 3: select values along the edges
- Input: isOccupied, notOccupied, hasNeighbors, noNeighbors
- Output: True, False

#### BVA Step 4: determine the test cases
- Test case 1:
  - Input: notOccupied, noNeighbors
  - Output: true

- Test case 2:
  - Input: isOccupied, hasNeighbors
  - Output: false

- Test case 3:
  - Input: notOccupied, HasNeighbors
  - Output: false

- Test case 4:
  - Input: isOccupied, noNeighbors
  - Output: false

### Feature 6:
Method: `public Boolean isBuildableBy(Player player)`
Note: this method is very similar to isBuildable but with an additional check of that 
      this Vertex must be touching one of the players roads.
#### BVA Step 1: describe the input and output
- Input: vertexes current adjacency state
- Output: A yes or no answer on whether or not you can build a city on the Vertex

#### BVA Step 2: determine the data type
- Input: Cases
- Output: True, False

#### BVA Step 3: select values along the edges
- Input: isOccupied, notOccupied, hasNeighbors, noNeighbors,
         isAdjacent to friendly road, notAdjacent to friendly road
- Output: True, False

#### BVA Step 4: determine the test cases
- Test case 1:
  - Input: notOccupied, noNeighbors, is adjacent to friendly road
  - Output: true

- Test case 2:
  - Input: isOccupied, hasNeighbors, is adjacent to friendly road
  - Output: false

- Test case 3:
  - Input: notOccupied, HasNeighbors, is adjacent to friendly road
  - Output: false

- Test case 4:
  - Input: isOccupied, noNeighbors, is adjacent to friendly road
  - Output: false

- Test case 5:
  - Input: notOccupied, noNeighbors, not adjacent to friendly road
  - Output: true

- Test case 6:
  - Input: isOccupied, hasNeighbors, not adjacent to friendly road
  - Output: false

- Test case 7:
  - Input: notOccupied, HasNeighbors, not adjacent to friendly road
  - Output: false

- Test case 8:
  - Input: isOccupied, noNeighbors, not adjacent to friendly road
  - Output: false

- Test case 9:
  - Input: notOccupied, noNeighbors, is adjacent to enemy road
  - Output: false

- Test case 10:
  - Input: notOccupied, noNeighbors, is adjacent to enemy road and friendly road
  - Output: true

### Feature 7: 
Method: `public void build(Player player)`
#### BVA Step 1: describe the input and output
- Input: vertexes adjacent state to ports, the player building
- Output: Side effects to the vertex and player involved. Vertex should now know which player owns it, and Player should have a new port if applicable

#### BVA Step 2: determine the data type
- Input: Cases
- Output: Cases

#### BVA Step 3: select values along the edges
- Input: Player 1, 2..., Vertex is adjacent to port/not, ports resource type/trade ratio
- Output: Vertex new player, player has new port/not, players new port has the correct states/not

#### BVA Step 4: determine the test cases
- Test case 1:
  - Input: player1, vertex is not adjacent to a port, other states unimportant
  - Output: player1 has no change to boosts available, vertex now is owned by player 1. 

- Test case 2:
  - Input: player1, vertex is adjacent to port with brick
  - Output: player1 now has brick trade boost, vertex now is owned by player 1.

- Test case 3:
  - Input: player1, vertex is adjacent to port with grain
  - Output: player1 now has grain trade boost, vertex now is owned by player 1.

- Test case 4:
  - Input: player1, vertex is adjacent to port with wool
  - Output: player1 now has wool trade boost, vertex now is owned by player 1.

- Test case 5:
  - Input: player1, vertex is adjacent to port with ore
  - Output: player1 now has ore trade boost, vertex now is owned by player 1.

- Test case 6:
  - Input: player1, vertex is adjacent to port with lumber
  - Output: player1 now has lumber trade boost, vertex now is owned by player 1.

- Test case 7:
  - Input: player1, vertex is adjacent to port with generic recourses
  - Output: player1 now has lumber trade boost, vertex now is owned by player 1.

- Test case 8:
  - Input: player1, vertex is adjacent to port with lumber, player already owns port with grain.
  - Output: player1 now has lumber and grain trade boosts, vertex now is owned by player 1.

- Test case 9:
  - Input: player1, vertex is adjacent to port with lumber, player already owns all other ports.
  - Output: player1 now has all trade boosts, vertex now is owned by player 1.

### Feature 8:
Method: `public Boolean isUpgradableBy(Player player)`

#### BVA Step 1: describe the input and output
- Input: The vertexes ownership state, and the vertexes development state
- Output: A yes or no answer on whether or not this vertex can be upgraded by the player.

#### BVA Step 2: determine the data type
- Input: Cases
- Output: Boolean

#### BVA Step 3: select values along the edges
- Input: Vertex is owned by the player/isn't, Vertex is already a city or not
- Output: true, false

#### BVA Step 4: determine the test cases
- Test case 1:
  - Input: Vertex is owned by the player, vertex is a settlement
  - Output: true

- Test case 2:
  - Input: Vertex is owned by the player, vertex is a city
  - Output: false

- Test case 3:
  - Input: Vertex is not owned by the player, vertex is a settlement
  - Output: false

- Test case 4:
  - Input: Vertex is not owned by the player, vertex is a city
  - Output: false

- Test case 5:
  - Input: Vertex is not owned by the player, vertex is undeveloped
  - Output: false
