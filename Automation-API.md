# How to use the Automation API

In this page I will try to explain the reasoning behind the Automation API, and how it is meant to be used.

## Reasoning, motivation and design

I developed this small API because the standard `IInventory` api was unfit for my block, which requires precise control over how many items are inserted or extracted.

I wanted an API that was purely for automation purposes, which means it should not need to worry about slots or stack limits: the consumer should just indicate what it wants to do, and if the operation is requesting items, how many. Inventory management operations, such as changing the slot contents, or clearing the inventory, are not just out of the scope, but actually harmful for the automation providers, because using those functions makes it impossible to control the cost of adding or removing items.

To satisfy the need to insert items, the API would contain a "push" operation, which would take an ItemStack, and return the remaining items the inventory was unable to accept. A null return value would indicate no items remained.

To satisfy the need to extract items, the API would contain a "pull" operation, which would take a limit, and a predicate function, so that the inventory can return the first accepted stack, and return up to the requested item count. The returned items may be less than the requested, or even null, to indicate no items matching the predicate were found.

## Implementation

The main interface in the API is `IInventoryAutomation`. It looks like this:
```Java
public interface IInventoryAutomation
{
    IInventoryAutomation getInventoryForSide(@Nonnull EnumFacing face);
    ItemStack pushItems(@Nonnull ItemStack stack);
    ItemStack pullItems(int limit, Predicate<ItemStack> filter);
    ItemStack extractItems(@Nonnull ItemStack stack, int wanted);
}
```

Starting from the top:
* **`getInventoryForSide`**: Allows automation inventories to get the corresponding inventory for a specific side. The return value can be null, if the machine can't connect from that side.
* **`pushItems`**: Allows automation blocks such as pipes to try to insert a stack into the inventory.
* **`pullItems`**: Allows automation blocks to request items. The predicate object can be used to filter the returned objects, if the pipe is configured to only extract certain things.
* **`extractItems`**: Allows automation blocks to request one specific type of item. Unline the `pullItems `above, this method should try to gather items from multiple slots if necessary, in order to fulfill the requested number.

The optional interface `IBrowsableInventory` allows looking up the stacks inside the inventory. For convenience, I decided to name the methods to coincide with the `IInventory` interface:
```Java
public interface IBrowsableInventory
{
    int getSizeInventory();
    ItemStack getStackInSlot(int index);
}
```

Their usage should be obvious. A big thing to not is that the returned stacks **MUST NOT** be modified, since that would break the contract of the Automation API whereas all the changes in the contents of the inventory must be done through the push/pull/extract operations.

## How to implement Automation inventories

For a new `TileEntity`, implement `IInventoryAutomation`, and optionally `IBrowsableInventory`. Reference implementations exist in `AutomationHelper`, but the exact implementation can be tweaked to fit the needs of the machine.

For an existing `TileEntity` design, you should implement `IInventoryAutomation` like above, but instead of implementing the functions manually, you can forward them to an `AutomationHelper` instance, which will perform the insertions and removals for you. Because you can't use "this" in the constructor, I suggest a getter like the following:
```Java
    private IInventoryAutomation automation;
    public IInventoryAutomation getAutomation()
    {
        if(automation == null)
        {
            automation = new AutomationHelper(this);
        }
        return automation;
    }
```

If you want to avoid exporting `IInventory` but also want to avoid writing new code, you could move the existing `IInventory` implementation to an inner class, and wrap that implementation with the `AutomationHelper`, instead of the `TileEntity` itself.

## How to speak with Automation inventories

The easier way to use the Automation API as a consumer, is through the `AutomationHelper` class. 

To obtain a wrapped `IInventoryAutomation`, you can call `AutomationHelper.get(object, direction)`, where the object param is any object that may or may not implement `IInventory`, `IInventoryAutomation`, or `ISidedInventory`, and the direction is an `EnumFacing` member indicating from which direction the actions will take place.

The resulting value from the helper method will either be an `IInventoryAutomation`, using the wrapper only if necessary, or null if the provided object does not implement any accepted interface. This means, if the object already implemented `IInventoryAutomation`, it will be returned as-is, without wrapping.