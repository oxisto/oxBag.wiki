Vanilla WoW Dev Notes

# Bag IDs

## -4 Tokens Bag
Whatever that is

## -2 Keyring
## -1 Bank Content
Note: only accessible while bank is open

## 0 Backpack
## 1-4 Bags on Character
## 5-10 Bags in Bank
Note: only accessible while bank is open


# Inventory IDs

The items can be accessed by
```
local itemLink = GetInventoryItemLink("player", inventoryID)
message(itemLink)
```

## 0-23: Equipped Player Items and Bags
Note: Only the bag itself, not the contents of the bag

To get a specific slot use (a list can be found on http://wowprogramming.com/docs/api/GetInventorySlotInfo). Need to check if all apply to Classic

```
inventoryID, texture = GetInventorySlotInfo("AmmoSlot")
message(inventoryID)
message(texture)
```
## 40-68: Slots and Bags in Player Bank
Note: Only the bags itself, not the contents of the bag

One can use the function `BankButtonIDToInvSlotID`. However all it does seem to do is calculating 39+i
```
local inventoryID = BankButtonIDToInvSlotID(1)
message(inventoryID)
```

