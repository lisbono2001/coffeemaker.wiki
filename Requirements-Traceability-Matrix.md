| Use Case ID |     Use Case      | Priority |   Status   | Test Case ID |              Test Case             |
|:-----------:|:-----------------:|:--------:|:----------:|:------------:|:----------------------------------:|
|      1      |   Waiting State   |   High   | Not Tested |     TCD1     | testWaitingState                   |
|      2      |    Add a Recipe   |  Medium  |   Passed   |     TCD2     | testAddRecipe                      |
|             |                   |          |   Passed   |     TCD3     | testAddRecipeCorrectness           |
|      3      |  Delete a Recipe  |  Medium  |   Passed   |     TCD4     | testDeleteRecipe                   |
|             |                   |          |   Failed   |     TCD5     | testDeleteRecipeCorrectness        |
|             |                   |          |   Passed   |     TCD6     | testDeleteRecipeSorting            |
|             |                   |          |   Passed   |     TCD7     | testDeleteLargerRecipe             |
|             |                   |          |   Failed   |     TCD8     | testDeleteSmallerRecipe            |
|      4      |   Edit a Recipe   |  Medium  |   Passed   |     TCD9     | testEditRecipe                     |
|             |                   |          |   Passed   |     TCD10    | testEditRecipeCorrectness          |
|             |                   |          |   Passed   |     TCD11    | testEditLargerRecipe               |
|             |                   |          |   Failed   |     TCD12    | testEditSmallerRecipe              |
|      5      |  Check Inventory  |   High   |   Passed   |     TCD13    | testCheckInventory                 |
|      6      |   Add Inventory   |   High   |   Passed   |     TCD14    | testAddInventory                   |
|             |                   |          |   Passed   |     TCD15    | testAddInventoryCorrectness        |
|             |                   |          |   Passed   |     TCD16    | testAddCoffeeInventoryException    |
|             |                   |          |   Passed   |     TCD17    | testAddMilkInventoryException      |
|             |                   |          |   Passed   |     TCD18    | testAddSugarInventoryException     |
|             |                   |          |   Passed   |     TCD19    | testAddChocolateInventoryException |
|             |                   |          |   Passed   |     TCD20    | testAddInventoryException          |
|      7      | Purchase Beverage |   High   |   Passed   |     TCD21    | testMakeCoffeeWithChange           |
|             |                   |          |   Passed   |     TCD22    | testMakeCoffeeWithNoChange         |
|             |                   |          |   Failed   |     TCD23    | testMakeCoffeeNotEnoughBalance     |
|             |                   |          |   Failed   |     TCD24    | testMakeCoffeeLargerRecipe         |