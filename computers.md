## Nuclearcraft processors supports computer methods:

* **getSlotContent(int id)** - returns table with item/fluid and amount
* **voidSlotContent(int id)**
* **int getSlotsCount()**
* **int getSlotMode(int slotId, int direction)** - returns input/output mode setting for selected slot and direction
* **int toggleSlotMode(int slotId, int direction)** - changes mode (push, pull, default, disabled..) for slot and returns resulted mode
* **int getRecipeProgress()**
* **boolean hasRecipe()**

## Fission reactor methods

* **boolean hasRecipe()**
* **int getDepletionProgress()**
* **double getMaxHeatCapacity()**
* **enableReactor()** - turn reactor on
* **disableReactor()** - turn reactor off
* **int getEnergyPerTick()**
* **int getEnergyStored()**
* **double getHeatMultiplier()**
* **int getModeratorsCount()**
* **int getHeatSinksCount()**
* **int getFuelCellsCount()**
* **int getCooling()**
* **int getHeat()**
* **int getHeatStored()**
* **void voidFuel()** - removes fuel from reactor
* **Object[] getFuelInSlot()** - returns table with item name and qty
