## Class: VertexGraph

### Feature 1:
Method: `public Vertex getVertex(int location)`

#### BVA Step 1: describe the input and output
Note: Vertex N refers to Vertex with locationID = N
- Input: The unique location identifier for the Vertex
- Output: The Vertex at that location

#### BVA Step 2: determine the data type
- Input: Cases or Interval[0, 53]
- Output: Cases

#### BVA Step 3: select values along the edges
- Input: -1(out of bounds), 0 , 1, 2, . . . 53, 54(out of bounds)
- Output: Vertex 0, Vertex 1, . . . Vertex 53, illegalArgumentException

#### BVA Step 4: determine the test cases
- Test case 0:
  - Input: 0
  - Output: Vertex 0

- Test case 1:
  - Input: 1
  - Output: Vertex 1

- Test case N (where 2 ≤ N ≤ 53):
  - Input: N
  - Output: Vertex N

- Test case 54:
  - Input: 54
  - Output: IllegalArgumentException

- Test case 55:
  - Input: -1
  - Output: IllegalArgumentException

### Feature 2:
Method: `public Port getPort(int location)`

#### BVA Step 1: describe the input and output
Note: Port N refers to Port with locationID = N
- Input: The unique location identifier for the Port, game type
- Output: The Port at that location, along with the resource it holds

#### BVA Step 2: determine the data type
- Input: Cases or Interval[0, 8]
- Output: Cases

#### BVA Step 3: select values along the edges
- Input: -1(out of bounds), 0 , 1, 2, . . . 8, 9(out of bounds), beginerGame, Advanced game
- Output: Port 0 (Any), Port 1 (Grain), . . . Port 8 (Lumber), illegalArgumentException

- Note: the resource type indicated is the default value for beginer mode.
#### BVA Step 4: determine the test cases
- Note: the first couple of cases assume beginner game, later test asserts that the ports are randomized if advanced
- Test case 0:
  - Input: 0
  - Output: Port 0 (Any)

- Test case 1:
  - Input: 1
  - Output: Port 1 (Grain)

- Test case 2:
  - Input: 2
  - Output: Port 2 (wool)

- Test case 3:
  - Input: 3
  - Output: Port 3 (Any)

- Test case 4:
  - Input: 4
  - Output: Port 4 (Ore)

- Test case 5:
  - Input: 5
  - Output: Port 5 (Any)

- Test case 6:
  - Input: 6
  - Output: Port 6 (Any)

- Test case 7:
  - Input: 7
  - Output: Port 7 (brick)

- Test case 8:
  - Input: 8
  - Output: Port 8 (lumber)

- Test case 9:
  - Input: 9
  - Output: IllegalArgumentException

- Test case 10:
  - Input: -1
  - Output: IllegalArgumentException

- Note: this is the tests that checks for randomization on advanced game
- Test case 11:
  - Input: port doesn't matter, Game is advanced type
  - Output: Ports should de distinct from default beginner setup.