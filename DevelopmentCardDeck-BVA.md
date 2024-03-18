#### Feature 1:
Method: `public DevelopmentCard[] createDeck()`

##### BVA Step 1: describe the input and output
- Input: none
- Output: 25 development cards in random order: 14 knight cards, 5 victory point cards, 2 road building, 2 year of plenty, and 2 monopoly.

##### BVA Step 2: determine the data type
- Input: none
- Output: Collection

##### BVA Step 3: select values along the edges
- Input: none
- Output: Array with all cards in random order

##### BVA Step 4: determine the test cases
- Test case 1: 
- Repeatedly call method assert that each time, the array is in non-starting order.

***

#### Feature 2:
Method: `public DevolpmentCard draw()`

##### BVA Step 1: describe the input and output
- Input: Card deck
- Output: The Card at last index

##### BVA Step 2: determine the data type
- Input: Collection
- Output: Object

##### BVA Step 3: select values along the edges
- Input: Empty, One object
- Output: Object

##### BVA Step 4: determine the test cases
- Test case 1: 
  - I: Empty Deck
  - O: Error
- Test case 2:
  - I: One Object
  - O: Object with matching info, Empty Array

***

