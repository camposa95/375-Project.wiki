#### Feature 1:
Method: `public Tile[] generateTiles()`

##### BVA Step 1: describe the input and output
- Input: none
- Output: A an array of predetermined game tiles

##### BVA Step 2: determine the data type
- Input: none
- Output: Collection

##### BVA Step 3: select values along the edges
- Input: none
- Output: Basic GameBoard Layout

##### BVA Step 4: determine the test cases
- Test case 1: 
- I: none
- O: Default ordered array
***

#### Feature 2:
Method: `public GameBoard shuffleTiles()`

##### BVA Step 1: describe the input and output
- Input: Array of gameboard tiles
- Output: Same array with shuffled tile locations

##### BVA Step 2: determine the data type
- Input: Collection
- Output: Collection

##### BVA Step 3: select values along the edges
- Input: Full collection, Empty Collection
- Output: Same collection different order, Error

##### BVA Step 4: determine the test cases
- Test case 1: 
  -I: Basic Board
  -O: Shuffled Board
- Test case 2:
  -I: Empty Board
  -O: Error

***

#### Feature 3:
Method: `public GameBoard shuffleDieValues()`

##### BVA Step 1: describe the input and output
- Input: Array of gameboard tiles
- Output: Same array with tile dieValues randomized.

##### BVA Step 2: determine the data type
- Input: Collection
- Output: Collection

##### BVA Step 3: select values along the edges
- Input: Defualt ordered terrains
- Output: Random ordered terrains

##### BVA Step 4: determine the test cases
- Test case 1: 
- I: Default ordered array
- O: Randomized array

***

