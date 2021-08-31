# Requirements Traceability Matrix

### Project Requirement ID : 
CFM01

### Document Name : 
Coffee Maker RTM

### Document Type : 
FRS

___

*Author	Theetouch Kasemarnontana*

Version	1

| Use Case ID |     Use Case      | Priority |   Status   | Test Case ID |              Test Case             |
|:-----------:|:-----------------:|:--------:|:----------:|:------------:|:----------------------------------:|
|      1      |   Waiting State   |   High   | Not Tested |     TCD1     | testWaitingState                   |
|      2      |    Add a Recipe   |  Medium  |            |     TCD2     | testAddRecipe                      |
|             |                   |          |            |     TCD3     | testAddRecipeCorrectness           |
|      3      |  Delete a Recipe  |  Medium  |            |     TCD4     | testDeleteRecipe                   |
|             |                   |          |            |     TCD5     | testDeleteRecipeCorrectness        |
|             |                   |          |            |     TCD6     | testDeleteRecipeSorting            |
|             |                   |          |            |     TCD7     | testDeleteLargerRecipe             |
|             |                   |          |            |     TCD8     | testDeleteSmallerRecipe            |
|      4      |   Edit a Recipe   |  Medium  |            |     TCD9     | testEditRecipe                     |
|             |                   |          |            |     TCD10    | testEditRecipeCorrectness          |
|             |                   |          |            |     TCD11    | testEditLargerRecipe               |
|             |                   |          |            |     TCD12    | testEditSmallerRecipe              |
|      5      |  Check Inventory  |   High   |            |     TCD13    | testCheckInventory                 |
|      6      |   Add Inventory   |   High   |            |     TCD14    | testAddInventory                   |
|             |                   |          |            |     TCD15    | testAddInventoryCorrectness        |
|             |                   |          |            |     TCD16    | testAddCoffeeInventoryException    |
|             |                   |          |            |     TCD17    | testAddMilkInventoryException      |
|             |                   |          |            |     TCD18    | testAddSugarInventoryException     |
|             |                   |          |            |     TCD19    | testAddChocolateInventoryException |
|             |                   |          |            |     TCD20    | testAddInventoryException          |
|      7      | Purchase Beverage |   High   |            |     TCD21    | testMakeCoffeeWithChange           |
|             |                   |          |            |     TCD22    | testMakeCoffeeWithNoChange         |
|             |                   |          |            |     TCD23    | testMakeCoffeeNotEnoughBalance     |
|             |                   |          |            |     TCD24    | testMakeCoffeeLargerRecipe         |