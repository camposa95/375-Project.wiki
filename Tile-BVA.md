### Feature 1: getAdjacentVertexes()
Method: `public Vertex[] getAdjacentVertexes()`

#### BVA Step 1: describe the input and output
Note: Vertex N refers to Vertex with uniqueId = N.
- Input: A tile
- Output: An array of Vertexes that make up its corners

#### BVA Step 2: determine the data type
- Input: Cases
- Output: No applicable type because content of returned array depends on the unique Vertex used

#### BVA Step 3: select values along the edges
- Input: Tile 0, Tile 1, ..., Tile 18
- Output: specific array contents will be hard-coded to the Tile, but it will have the following properties:
  - 6 elements with Array.length = 6
  - Vertexes will be listed in order of lowest ID to highest ID

#### BVA Step 4: determine the test cases
- Test case 0:
  - Input: Tile 0
  - Output: [Vertex 0, Vertex 1, Vertex 2, Vertex 8, Vertex 9, Vertex 10]

- Test case 1:
  - Input: Tile 1
  - Output: [Vertex 2, Vertex 3, Vertex 4, Vertex 10, Vertex 11, Vertex 12]

- Test case 2:
  - Input: Tile 2
  - Output: [Vertex 4, Vertex 5, Vertex 6, Vertex 12, Vertex 13, Vertex 14]

- Test case 3:
  - Input: Tile 3
  - Output: [Vertex 7, Vertex 8, Vertex 9, Vertex 17, Vertex 18, Vertex 19]

- Test case 4:
  - Input: Tile 4
  - Output: [Vertex 9, Vertex 10, Vertex 11, Vertex 19, Vertex 20, Vertex 21]

- Test case 5:
  - Input: Tile 5
  - Output: [Vertex 11, Vertex 12, Vertex 13, Vertex 21, Vertex 22, Vertex 23]

- Test case 6:
  - Input: Tile 6
  - Output: [Vertex 13, Vertex 14, Vertex 15, Vertex 23, Vertex 24, Vertex 25]

- Test case 7:
  - Input: Tile 7
  - Output: [Vertex 16, Vertex 17, Vertex 18, Vertex 27, Vertex 28, Vertex 29]

- Test case 8:
  - Input: Tile 8
  - Output: [Vertex 18, Vertex 19, Vertex 20, Vertex 29, Vertex 30, Vertex 31]

- Test case 9:
  - Input: Tile 9
  - Output: [Vertex 20, Vertex 21, Vertex 22, Vertex 31, Vertex 32, Vertex 33]

- Test case 10:
  - Input: Tile 10
  - Output: [Vertex 22, Vertex 23, Vertex 24, Vertex 33, Vertex 34, Vertex 35]

- Test case 11:
  - Input: Tile 11
  - Output: [Vertex 24, Vertex 25, Vertex 26, Vertex 35, Vertex 36, Vertex 37]

- Test case 12:
  - Input: Tile 12
  - Output: [Vertex 28, Vertex 29, Vertex 30, Vertex 38, Vertex 39, Vertex 40]

- Test case 13:
  - Input: Tile 13
  - Output: [Vertex 30, Vertex 31, Vertex 32, Vertex 40, Vertex 41, Vertex 42]

- Test case 14:
  - Input: Tile 14
  - Output: [Vertex 32, Vertex 33, Vertex 34, Vertex 42, Vertex 43, Vertex 44]

- Test case 15:
  - Input: Tile 15
  - Output: [Vertex 34, Vertex 35, Vertex 36, Vertex 44, Vertex 45, Vertex 46]

- Test case 16:
  - Input: Tile 16
  - Output: [Vertex 39, Vertex 40, Vertex 41, Vertex 47, Vertex 48, Vertex 49]

- Test case 17:
  - Input: Tile 17
  - Output: [Vertex 41, Vertex 42, Vertex 43, Vertex 49, Vertex 50, Vertex 51]

- Test case 18:
  - Input: Tile 18
  - Output: [Vertex 43, Vertex 44, Vertex 45, Vertex 51, Vertex 52, Vertex 53]
