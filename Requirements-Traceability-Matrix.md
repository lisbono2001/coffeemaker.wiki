| Use Case ID |     Use Case      | Priority |   Status   | Test Case ID |              Test Case             |
|:-----------:|:-----------------:|:--------:|:----------:|:------------:|:----------------------------------:|
|      1      |   Waiting State   |   High   | Not Tested |     [TCC1](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L102-L104)     | testWaitingState                   |
|      2      |    Add a Recipe   |  Medium  |   Passed   |     [TCC2](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L113-L114)     | testAddRecipe                      |
|             |                   |          |   Passed   |     [TCC3](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L126-L140)     | testAddRecipeCorrectness           |
|      3      |  Delete a Recipe  |  Medium  |   Passed   |     [TCC4](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L149-L153)     | testDeleteRecipe                   |
|             |                   |          |   Failed   |     [TCC5](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L162-168)     | testDeleteRecipeCorrectness        |
|             |                   |          |   Passed   |     [TCC6](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L177-L183)     | testDeleteRecipeSorting            |
|             |                   |          |   Passed   |     [TCC7](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L192-L196)     | testDeleteLargerRecipe             |
|             |                   |          |   Failed   |     [TCC8](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L205-L209)     | testDeleteSmallerRecipe            |
|      4      |   Edit a Recipe   |  Medium  |   Passed   |     [TCC9](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L218-L222)     | testEditRecipe                     |
|             |                   |          |   Passed   |     [TCC10](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L232-L237)    | testEditRecipeCorrectness          |
|             |                   |          |   Passed   |     [TCC11](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L246-L250)    | testEditLargerRecipe               |
|             |                   |          |   Failed   |     [TCC12](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L259-L263)    | testEditSmallerRecipe              |
|             |                   |          |   Passed   |     [TCR1]  | testSetChocolateTextException                  |
|             |                   |          |   Passed   |     [TCR2]  | testSetChocolateNegativeException              |
|             |                   |          |   Passed   |     [TCR3]  | testSetCoffeeTextException                     |
|             |                   |          |   Passed   |     [TCR4]  | testSetCoffeeNegativeException                 |
|             |                   |          |   Passed   |     [TCR5]  | testSetMilkTextException                       |
|             |                   |          |   Passed   |     [TCR6]  | testSetMilkNegativeException                   |
|             |                   |          |   Passed   |     [TCR7]  | testSetSugarTextException                      |
|             |                   |          |   Passed   |     [TCR8]  | testSetSugarNegativeException                  |
|             |                   |          |   Passed   |     [TCR9]  | testSetPriceTextException                      |
|             |                   |          |   Passed   |     [TCR10]  | testSetPriceNegativeException                 |
|             |                   |          |   Passed   |     [TCR11]  | testSetRecipeCorrectly                        |
|             |                   |          |   Passed   |     [TCR19]  | testSetNameNull                               |
|      5      |  Compare Recipe   |  Medium  |   Passed   |     [TCR12]  | testEqualsSameObject                          |
|             |                   |          |   Passed   |     [TCR13]  | testEqualsToNull                              |
|             |                   |          |   Passed   |     [TCR14]  | testEqualsToAnotherObject                     |
|             |                   |          |   Passed   |     [TCR15]  | testNullNamedEqualsToAnotherNamedObject       |
|             |                   |          |   Passed   |     [TCR16]  | testNullNamedEqualsToAnotherNullNamedObject   |
|             |                   |          |   Passed   |     [TCR17]  | testOnlySameNameRecipe                        |
|             |                   |          |   Passed   |     [TCR18]  | testHashCode                                  |
|      6      |  Check Inventory  |   High   |   Passed   |     [TCC13](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L273-L287)    | testCheckInventory                 |
|      7      |   Add Inventory   |   High   |   Passed   |     [TCC14](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L299-L302)    | testAddInventory                   |
|             |                   |          |   Passed   |     [TCC15](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L314-L329)    | testAddInventoryCorrectness        |
|             |                   |          |   Passed   |     [TCC16](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L342-L345)    | testAddCoffeeInventoryException    |
|             |                   |          |   Passed   |     [TCC17](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L358-L361)    | testAddMilkInventoryException      |
|             |                   |          |   Passed   |     [TCC18](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L374-L377)    | testAddSugarInventoryException     |
|             |                   |          |   Passed   |     [TCC19](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L390-L393)    | testAddChocolateInventoryException |
|             |                   |          |   Passed   |     [TCC20](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L406-L409)    | testAddInventoryException          |
|             |                   |          |   Passed   |     [TCI1]         | testAddChocolateTextException |
|             |                   |          |   Passed   |     [TCI2]         | testAddChocolateNegativeNumberException |
|             |                   |          |   Passed   |     [TCI3]         | testAddCoffeeTextException |
|             |                   |          |   Passed   |     [TCI4]         | testAddCoffeeNegativeNumberException |
|             |                   |          |   Passed   |     [TCI5]         | testAddMilkTextException |
|             |                   |          |   Passed   |     [TCI6]         | testAddMilkNegativeNumberException |
|             |                   |          |   Passed   |     [TCI7]         | testAddSugarTextException |
|             |                   |          |   Passed   |     [TCI8]         | testAddSugarNegativeNumberException |
|      8      | Set Inventory     |   Low    |   Failed   |     [TCI9]         | testSetChocolateNegativeNumber |
|             |                   |          |   Failed   |     [TCI10]         | testSetCoffeeNegativeNumber |
|             |                   |          |   Failed   |     [TCI11]         | testSetMilkNegativeNumber |
|             |                   |          |   Failed   |     [TCI12]         | testSetSugarNegativeNumber |
|      9      | Purchase Beverage |   High   |   Passed   |     [TCC21](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L419-L423)    | testMakeCoffeeWithChange           |
|             |                   |          |   Passed   |     [TCC22](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L433-L437)    | testMakeCoffeeWithNoChange         |
|             |                   |          |   Passed   |     [TCC23](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L447-L451)    | testMakeCoffeeNotEnoughBalance     |
|             |                   |          |   Failed   |     [TCC24](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L462-L466)    | testMakeCoffeeLargerRecipe         |
|             |                   |          |   Failed   |     [TCC25](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L477-L481)    | testMakeCoffeeSmallerRecipe         |
|             |                   |          |   Failed   |     [TCC26](https://github.com/lisbono2001/coffeemaker/blob/main/src/test/java/edu/ncsu/csc326/coffeemaker/CoffeeMakerTest.java#L492-L497)    | testMakeCoffeeOutOfInventory        |