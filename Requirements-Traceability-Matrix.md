| Use Case ID |     Use Case      | Priority |   Status   | Test Case ID |              Test Case             |
|:-----------:|:-----------------:|:--------:|:----------:|:------------:|:----------------------------------:|
|      1      |   Waiting State   |   High   | Not Tested |     TCC1    | testWaitingState                   |
|      2      |    Add a Recipe   |  Medium  |   Passed   |     TCC2    | testAddRecipe                      |
|             |                   |          |   Passed   |     TCC3    | testAddRecipeCorrectness           |
|      3      |  Delete a Recipe  |  Medium  |   Passed   |     TCC4    | testDeleteRecipe                   |
|             |                   |          |   Failed   |     TCC5    | testDeleteRecipeCorrectness        |
|             |                   |          |   Passed   |     TCC6    | testDeleteRecipeSorting            |
|             |                   |          |   Passed   |     TCC7    | testDeleteLargerRecipe             |
|             |                   |          |   Failed   |     TCC8    | testDeleteSmallerRecipe            |
|      4      |   Edit a Recipe   |  Medium  |   Passed   |     TCC9    | testEditRecipe                     |
|             |                   |          |   Passed   |     TCC10   | testEditRecipeCorrectness          |
|             |                   |          |   Passed   |     TCC11   | testEditLargerRecipe               |
|             |                   |          |   Failed   |     TCC12   | testEditSmallerRecipe              |
|             |                   |          |   Passed   |     TCR1    | testSetChocolateTextException      |
|             |                   |          |   Passed   |     TCR2    | testSetChocolateNegativeException  |
|             |                   |          |   Passed   |     TCR3    | testSetCoffeeTextException         |
|             |                   |          |   Passed   |     TCR4    | testSetCoffeeNegativeException     |
|             |                   |          |   Passed   |     TCR5    | testSetMilkTextException           |
|             |                   |          |   Passed   |     TCR6    | testSetMilkNegativeException       |
|             |                   |          |   Passed   |     TCR7    | testSetSugarTextException          |
|             |                   |          |   Passed   |     TCR8    | testSetSugarNegativeException      |
|             |                   |          |   Passed   |     TCR9    | testSetPriceTextException          |
|             |                   |          |   Passed   |     TCR10   | testSetPriceNegativeException      |
|             |                   |          |   Passed   |     TCR11   | testSetRecipeCorrectly             |
|             |                   |          |   Passed   |     TCR19   | testSetNameNull                    |
|      5      |   Add Inventory   |   High   |   Passed   |     TCC14   | testAddInventory                   |
|             |                   |          |   Passed   |     TCC15   | testAddInventoryCorrectness        |
|             |                   |          |   Passed   |     TCC16   | testAddCoffeeInventoryException    |
|             |                   |          |   Passed   |     TCC17   | testAddMilkInventoryException      |
|             |                   |          |   Passed   |     TCC18   | testAddSugarInventoryException     |
|             |                   |          |   Passed   |     TCC19    | testAddChocolateInventoryException      |
|             |                   |          |   Passed   |     TCC20    | testAddInventoryException               |
|             |                   |          |   Passed   |     TCI1     | testAddChocolateTextException           |
|             |                   |          |   Passed   |     TCI2     | testAddChocolateNegativeNumberException |
|             |                   |          |   Passed   |     TCI3     | testAddCoffeeTextException              |
|             |                   |          |   Passed   |     TCI4     | testAddCoffeeNegativeNumberException    |
|             |                   |          |   Passed   |     TCI5     | testAddMilkTextException                | 
|             |                   |          |   Passed   |     TCI6     | testAddMilkNegativeNumberException      |
|             |                   |          |   Passed   |     TCI7     | testAddSugarTextException               |
|             |                   |          |   Passed   |     TCI8     | testAddSugarNegativeNumberException     |
|             |  Compare Recipe   |  Medium  |   Passed   |     TCR12    | testEqualsSameObject                          |
|             |                   |          |   Passed   |     TCR13    | testEqualsToNull                              |
|             |                   |          |   Passed   |     TCR14    | testEqualsToAnotherObject                     |
|             |                   |          |   Passed   |     TCR15    | testNullNamedEqualsToAnotherNamedObject       |
|             |                   |          |   Passed   |     TCR16    | testNullNamedEqualsToAnotherNullNamedObject   |
|             |                   |          |   Passed   |     TCR17    | testOnlySameNameRecipe                        |
|             |                   |          |   Passed   |     TCR18    | testHashCode                                  |
|      6      |  Check Inventory  |   High   |   Passed   |     TCC13    | testCheckInventory                 |
|             |  Set Inventory    |   Low    |   Failed   |     TCI9     | testSetChocolateNegativeNumber     |
|             |                   |          |   Failed   |     TCI10    | testSetCoffeeNegativeNumber        |
|             |                   |          |   Failed   |     TCI11    | testSetMilkNegativeNumber          |
|             |                   |          |   Failed   |     TCI12    | testSetSugarNegativeNumber         |
|      7      | Purchase Beverage |   High   |   Passed   |     TCC21    | testMakeCoffeeWithChange           |
|             |                   |          |   Passed   |     TCC22    | testMakeCoffeeWithNoChange         |
|             |                   |          |   Passed   |     TCC23    | testMakeCoffeeNotEnoughBalance     |
|             |                   |          |   Failed   |     TCC24    | testMakeCoffeeLargerRecipe          |
|             |                   |          |   Failed   |     TCC25    | testMakeCoffeeSmallerRecipe         |
|             |                   |          |   Failed   |     TCC26    | testMakeCoffeeOutOfInventory        |
|             |                   |          |   Failed   |     TCC27    | testInventoryMakeCoffeeSuccess      |
|             |                   |          |   Failed   |     TCC28    | testInventoryMakeCoffeeSmallerRecipe         |
|             |                   |          |   Failed   |     TCC29    | testInventoryMakeCoffeeLargerRecipe          |
|             |                   |          |   Failed   |     TCC30    | testInventoryMakeCoffeeOurOfInventory        |
|             |                   |          |   Failed   |     TCC31    | testInventoryMakeCoffeeNotEnoughBalance      |