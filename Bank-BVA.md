#### Feature 1:
Method: public static boolean removeResource(String type, int amount)

##### BVA Step 1: describe the input and output
- Input:
  - Bank: collection of resource types and their amounts (19 total of each initially)
  - type: the type of resource we are removing
  - amount: the amount of the above resource type we are removing from the bank
- Output: boolean representing if the operation was successful or not

##### BVA Step 2: determine the data type
- Bank: collection
- type: String
- amount: Interval [0,19]
- Output: boolean

##### BVA Step 3: select values along the edges
- bank: empty, full, 1 more than asked to remove
- amount: 0, 1, 2, 19, 20
- output: true, false

##### BVA Step 4: determine the test cases
- testRemoveResource_0Lumber_throwIllegalArgumentException
- testRemoveResource_emptyBank_returnFalse
- testRemoveReosurce_1Lumber_1InBank_returnTrue
- testRemoveResource_1Lumber_fullBank_returnTrue
- testRemoveResource_2Lumber_1InBank_returnFalse
- testRemoveResource_19Lumber_fullBank_returnTrue
- testRemoveResource_20Lumber_fullBank_throwIllegalArgumentException
- testRemoveResource_1Desert_throwIllegalArgumentException


#### Feature 2: 
Method: public static boolean addResource(String type, int amount)

##### BVA Step 1: describe the input and output
- Input:
  - Bank: collection of resource types and their amounts (19 total of each initially)
  - type: the type of resource we are adding
  - amount: the amount of the above resource type we are adding to the bank
- Output: boolean representing if the operation was successful or not

##### BVA Step 2: determine the data type
- Bank: collection
- type: String
- amount: Interval [0,19]
- Output: boolean

##### BVA Step 3: select values along the edges
- bank: empty, full, 1 more than asked to add
- amount: 0, 1, 2, 19, 20
- output: true, false

##### BVA Step 4: determine the test cases
- testAddResource_0Lumber_throwIllegalArgumentException
- testAddResource_1Lumber_emptyBank_returnTrue
- testAddResource_1Lumber_fullBank_returnFalse
- testAddResource_19Lumber_emptyBank_returnTrue
- testAddResource_20Lumber_emptyBank_throwIllegalArgumentException
- testAddResource_1Desert_throwIllegalArgumentException

#### Feature 3: 
Method: public static int getResourceAmount(Terrain type)

##### BVA Step 1: describe the input and output
- Input:
  - Bank: collection of resource types and their amounts (19 total of each initially)
  - type: the type of resource we are adding (enum)
- Output: amount in the internal data structure (max 19, min 0)

##### BVA Step 2: determine the data type
- Bank: collection
- type: Case
- output: Interval [0,19]

##### BVA Step 3: select values along the edges
- Bank: full, empty, 1
- type: desert/not desert
- output: 0,1,19

##### BVA Step 4: determine the test cases
- testGetResourceAmount_Lumber_FullBank_Return19
- testGetResourceAmount_Lumber_Emptybank_Return0
- testGetResourceAmount_Lumber_1InBank_Return1
- testGetResourceAmount_Desert_ReturnIllegalArgumentException


#### Feature 4:
public boolean addResources(Resource[] resources)

##### BVA Step 1: describe the input and output
- Input: 
  - Bank: this
  - resources: list of resource cards being added to the Hand
- Output: boolean value representing if the operation was successful or not

##### BVA Step 2: determine the data type
- Bank: Collection
- resources: collection
- output: boolean

##### BVA Step 3: select values along the edges
- Bank: empty, 1 of each resource, full
- resources: empty, 1 size, full of one type of resource, more than 19 resources
- output: true, false

##### BVA Step 4: determine the test cases
- testAddResources_emptyResources__anyBank_returnTrue
- testAddResources_1OfEach_emptyBank_returnTrue
- testAddResources_1OfEach_fullBank_returnFalse
- testAddResources_emptyBank_20Lumber_returnFalse
- testAddResources_1Lumber1Brick_noLumber19BrickInBank_returnFalse

#### Feature 5:
Method: public boolean removeResources(Resource[] resources)

##### BVA Step 1: describe the input and output
- Input: 
  - Bank: this
  - resources: list of resource cards being removed from the Bank
- Output: boolean value representing if the operation was successful or not

##### BVA Step 2: determine the data type
- Bank: Collection
- resources: collection
- output: boolean

##### BVA Step 3: select values along the edges
- Bank: empty, 1 of each resource, full
- resources: empty, 1 size, full of one type of resource, more than 19 resources
- output: true, false

##### BVA Step 4: determine the test cases
- testRemoveResources_emptyList_returnTrue
- testRemoveResources_1OfEach_emptyBank_returnFalse
- testRemoveResources_1OfEach_fullBank_returnTrue
- testRemoveResources_20Lumber_19LumberInBank_returnFalse
- testRemoveResources_1Lumber1Brick_1LumberNoBrickInBank_returnFalse
