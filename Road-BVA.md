## Class: Road

### Feature 1:
Method: `public Road[] getAdjacentRoads()`

#### BVA Step 1: describe the input and output
Note: Road N refers to Road with uniqueId = N.
- Input: The Road, initialization state of the graph
- Output: An array of Roads that it is adjacent to, or an error if they are uninitialized correctly

#### BVA Step 2: determine the data type
- Input: Cases
- Output: No applicable type because content of returned array depends on the unique road used, Error

#### BVA Step 3: select values along the edges
- Input: Road 0, Road 1, . . . Road 71, initialized correctly, initialized incorrectly
- Output: specific array contents will be hardcoded to the Road, but it will have the following properties:
  - Maximum of 4 elements with Array.length = number of adjacent Roads
  - Roads will be listed in order of lowest ID to highest ID, RuntimeException


#### BVA Step 4: Determine the test cases
- Note: We must test every case individually which means lots of test cases with hard-coded expected values because the Roads are hard-coded
- Also Note: test cases 0-71 assume they graphs are correctly initialized, later ones test initialization
- Test case 0:
  - Input: Road 0
  - Output: [Road 1, Road 6]

- Test case N (where N in (1, 3)):
  - Input: Vertex N 
  - Output: [Road N-1, Road N+1, Road N+(6-i)]

- Test case N (where N in (2, 4)):
  - Input: Vertex N 
  - Output: [Road N-1, Road N+1, Road N+(5-i)]

- Test case 5:
  - Input: Road 5 
  - Output: [Road 4, Road 9]

- Test case 6:
  - Input: Road 6 
  - Output: [Road 0, Road 10, Road 11]

- Test case N (where N in (7, 8)):
  - Input: Vertex N 
  - Output: [Road N-(6-i), Road N-(5-i), Road N+(5+i), Road N+(6+i)]

- Test case 9:
  - Input: Road 9 
  - Output: [Road 5, Road 16, Road 17]

- Test case 10:
  - Input: Road 10
  - Output: [Road 6, Road 11, Road 18]

- Test case N (where N in (11, 13, 15)):
  - Input: Vertex N 
  - Output: [Road N-(5+i), Road N-1, Road N+1, Road N+(8-i)]

- Test case N (where N in (12, 14, 16)):
  - Input: Vertex N 
  - Output: [Road N-(5+i), Road N-1, Road N+1, Road N+(7-i)]

- Test case 17:
  - Input: Road 17 
  - Output: [Road 9, Road 16, Road 22]

- Test case 18:
  - Input: Road 18
  - Output: [Road 10, Road 23, Road 24]

- Test case N (where N in (19, 20, 21)):
  - Input: Vertex N 
  - Output: [Road N-(8-i), Road N-(7-i), Road N+(6+i), Road N+(7+i)]

- Test case 22:
  - Input: Road 22 
  - Output: [Road 17, Road 31, Road 32]

- Test case 23:
  - Input: Road 23 
  - Output: [Road 18, Road 24, Road 33]

- Test case N (where N in (24, 26, 28, 30)):
  - Input: Vertex N 
  - Output: [Road N-(6+i), Road N-1, Road N+1, Road N+(10-i)]

- Test case N (where N in (25, 27, 29, 31)):
  - Input: Vertex N 
  - Output: [Road N-(6+i), Road N-1, Road N+1, Road N+(9-i)]

- Test case 32:
  - Input: Road 32 
  - Output: [Road 22, Road 31, Road 38]

- Test case 33:
  - Input: Road 33 
  - Output: [Road 23, Road 39]

- Test case N (where N in (34, 35, 36, 37)):
  - Input: Vertex N 
  - Output: [Road N-(10-i), Road N-(9-i), Road N+(6+i), Road N+(7+i)]

- Test case 38:
  - Input: Road 38 
  - Output: [Road 32, Road 48]

- Test case 39:
  - Input: Road 39 
  - Output: [Road 33, Road 40, Road 49]

- Test case N (where N in (40, 42, 44, 46)):
  - Input: Vertex N 
  - Output: [Road N-(6+i), Road N-1, Road N+1, Road N+(9-i)]

- Test case N (where N in (41, 43, 45, 47)):
  - Input: Vertex N 
  - Output: [Road N-(7+i), Road N-1, Road N+1, Road N+(9-i)]

- Test case 48:
  - Input: Road 48
  - Output: [Road 38, Road 47, Road 53]

- Test case 49:
  - Input: Road 49 
  - Output: [Road 39, Road 40, Road 54]

- Test case N (where N in (50, 51, 52)):
  - Input: Vertex N 
  - Output: [Road N-(9-i), Road N-(8-i), Road N+(5+i), Road N+(6+i)]

- Test case 53:
  - Input: Road 53 
  - Output: [Road 47, Road 48, Road 61]

- Test case 54:
  - Input: Road 54 
  - Output: [Road 49, Road 55, Road 62]

- Test case N (where N in (55, 57, 59)):
  - Input: Vertex N 
  - Output: [Road N-(5+i), Road N-1, Road N+1, Road N+(7-i)]

- Test case N (where N in (56, 58, 60)):
  - Input: Vertex N 
  - Output: [Road N-(6+i), Road N-1, Road N+1, Road N+(7-i)]

- Test case 61:
  - Input: Road 61 
  - Output: [Road 53, Road 60, Road 65]

- Test case 62:
  - Input: Road 62 
  - Output: [Road 54, Road 55, Road 66]

- Test case N (where N in (63, 64)):
  - Input: Vertex N 
  - Output: [Road N-(7-i), Road N-(6-i), Road N+(4+i), Road N+(5+i)]

- Test case 65:
  - Input: Road 65
  - Output: [Road 60, Road 61, Road 71]

- Test case 66:
  - Input: Road 66 
  - Output: [Road 62, Road 67]

- Test case N (where N in (67, 69)):
  - Input: Vertex N 
  - Output: [Road N-(4+i), Road N-1, Road N+1]

- Test case N (where N in (68, 70)):
  - Input: Vertex N 
  - Output: [Road N-(5+i), Road N-1, Road N+1]

- Test case 71:
  - Input: Road 71 
  - Output: [Road 65, Road 70]

- Test case 72:
  - Input: Incorrect filepath for initialization file
  - Output: runtimeException with appropriate message

- Test case 73:
  - Input: Initialization is never done
  - Output: runtimeException with appropriate message


### Feature 2:
Method: `public Road[] getAdjacentVertexes()`

#### BVA Step 1: describe the input and output
Note: Road N refers to Road with uniqueId = N.
- Input: The Road, initialization state of the graph
- Output: An array of Vertexes that it is adjacent to, An error if the graph is incorrectly initialized

#### BVA Step 2: determine the data type
- Input: Cases, correctlyTnitialized, incorrectlyInitialized
- Output: No applicable type because content of returned array depends on the unique Road used, Error

#### BVA Step 3: select values along the edges
- Input: Road 0, Road 1, . . . Road 71
- Output: specific array contents will be hard-coded to the Road, but it will have the following properties:
  - 2 elements with array.length = 2
  - Vertexes will be listed in order of lowest ID to highest ID, RuntimeException

#### BVA Step 4: determine the test cases
- Note: We must test every case individually which means lots of test cases with hard-coded expected values because the Roads are hard-coded
- Also Note: test cases 0-71 assume the graph is initialized correctly, later cases test correct initialization.

- Test case N (where N in [0, 5]):
  - Input: Road N 
  - Output: [Vertex N, Vertex N+1]

- Test case N (where N in [6, 9]):
  - Input: Road N 
  - Output: [Vertex N-(6-i), Vertex N+(2+i)]

- Test case N (where N in [10, 17]):
  - Input: Road N 
  - Output: [Vertex N-3, Vertex N-2]

- Test case N (where N in [18, 22]):
  - Input: Road N 
  - Output: [Vertex N-(11-i), Vertex N+(-1+i)]

- Test case N (where N in [23, 32]):
  - Input: Road N 
  - Output: [Vertex N-7, Vertex N-6]

- Test case N (where N in [33, 38]):
  - Input: Road N 
  - Output: [Vertex N-(17-i), Vertex N-(6-i)]

- Test case N (where N in [39, 48]):
  - Input: Road N 
  - Output: [Vertex N-12, Vertex N-11]

- Test case N (where N in [49, 53]):
  - Input: Road N 
  - Output: [Vertex N-(21-i), Vertex N-(11-i)]

- Test case N (where N in [54, 61]):
  - Input: Road N 
  - Output: [Vertex N-16, Vertex N-15]

- Test case N (where N in [62, 65]):
  - Input: Road N 
  - Output: [Vertex N-(23-i), Vertex N-(15-i)]

- Test case N (where N in [66, 71]):
  - Input: Road N 
  - Output: [Vertex N-19, Vertex N-18]

- Test case 72:
  - Input: Incorrect filepath for initialization file
  - Output: runtimeException with appropriate message

- Test case 73:
  - Input: Initialization is never done
  - Output: runtimeException with appropriate message

### Feature 3:
Method: `public boolean isBuildable()`

#### BVA Step 1: describe the input and output
- Input: The Roads state of occupancy
- Output: A yes or no answer on whether it is possible to build this Road

#### BVA Step 2: determine the data type
- Input: Cases
- Output: Boolean

#### BVA Step 3: select values along the edges
- Input: isOccupied, notOccupied
- Output: true, false

#### BVA Step 4: Determine the test cases
- Test case 1:
  - Input: isOccupied
  - Output: false

- Test case 2:
  - Input: notOccupied
  - Output: true

### Feature 4:
Method: `public boolean isAdjacentTo(Vertex vertex)

#### BVA Step 1: describe the input and output
- Input: The Roads state of adjacency, and the Vertex
- Output: A yes or no answer on whether it the given Vertex is adjacent to this Road

#### BVA Step 2: determine the data type
- Input: Cases
- Output: Boolean

#### BVA Step 3: select values along the edges
- Input: isNeighbor, notNeighbor
- Output: true, false

#### BVA Step 4: Determine the test cases
- Test case 1:
  - Input: isNeighbor
  - Output: true

- Test case 2:
  - Input: notNeighbor
  - Output: false

### Feature 5:
Method: `public boolean isBuildableBy(Player player)`

#### BVA Step 1: describe the input and output
- Input: The Roads state of occupancy, the roads state of adjacency, the Graphs layout state
- Output: A yes or no answer on whether it is possible to build this Road by the player without violating placement rules during regular play

#### BVA Step 2: determine the data type
- Input: Cases
- Output: Boolean

#### BVA Step 3: select values along the edges
- Input: isOccupied, notOccupied, isAdjacent to friendly road, notAdjacent to friendly road, isAdjacent to friendly vertex, notAdjacent to friendly vertex, isBlocked by enemy, notBlocked by enemy.
- Output: true, false

#### BVA Step 4: Determine the test cases
- Test case 0:
  - Input: Road is occupied by player trying to place(other states do not matter)
  - Output: false

- Test case 1:
  - Input: Road is occupied by enemy (other states do not matter)
  - Output: false

- Test case 2:
  - Input: notOccupied, connects to a friendly vertex, not connected to enemy vertex
  - Output: true

- Test case 3:
  - Input: notOccupied, connects to a friendly vertex, connected to enemy vertex
  - Output: true

- Test case 4:
  - Input: isOccupied, connects to a friendly vertex (other states do not matter)
  - Output: false

- Note: If it is adjacent to a road, it cannot also be to a vertex by mutual exclusivity
- Test case 5:
  - Input: notOccupied, connects to a friendly Road, friendly road is not adjacent to an enemy vertex or road,
           new road is not adjacent to an enemy vertex or road
  - Output: true

- Test case 6:
  - Input: notOccupied, connects to a friendly Road, friendly road is not adjacent to an enemy vertex or road,
           new road is adjacent to enemy road
  - Output: true

- Test case 7:
  - Input: notOccupied, connects to a friendly Road, friendly road is not adjacent to an enemy vertex or road,
           new road is adjacent to enemy vertex
  - Output: true

- Test case 8:
  - Input: notOccupied, connects to a friendly Road, friendly road is adjacent to an enemy road,
           new road is not adjacent to an enemy vertex
  - Output: true

- Test case 9:
  - Input: notOccupied, connects to a friendly Road, friendly road is adjacent to an enemy road,
           new road is adjacent to an enemy vertex
  - Output: true

- Test case 10:
  - Input: notOccupied, connects to a friendly Road, friendly road is adjacent to an enemy vertex
  - Output: false

- Test case 11:
  - Input: notOccupied, connects to 2 friendly Roads, one friendly road is adjacent to an enemy vertex, the other 
           isn't adjacent to any
  - Output: true

- Test case 12:
  - Input: notOccupied, connects to 2 friendly Roads, one friendly road is adjacent to an enemy vertex, the other 
           is to a friendly
  - Output: true

- Test case 13:
  - Input: notOccupied, not adjacent to friendly road, not adjacent to friendly city
  - Output: false

