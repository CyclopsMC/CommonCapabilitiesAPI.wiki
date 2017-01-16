The [`ISlotlessItemHandler`](https://github.com/CyclopsMC/CommonCapabilitiesAPI/blob/master-1.9/capability/itemhandler/ISlotlessItemHandler.java) was introduced to move more reponsibility to the direction of the capability provider.
This does not require capability consumers to loop over all slots anymore.
Instead, they can ask the handler for any item to be retrieved or inserted in a slot-agnostic manner.

This capability is always meant to exist _together_ with the regular `IItemHandler`.
For cases where a complete overview of the inventory is required, the default handler should be used.

One example in which this capability is used is [Colossal Chests](https://minecraft.curseforge.com/projects/colossal-chests).
This mod introduces chests that can easily have inventories with half a million of slots.
This does not scale very well for naive item transfer algorithms that use the default `IItemHandler`,
because this requires continuous looping over all slots.
When using the `ISlotlessItemHandler`, the responsibility for extracting and inserting items lies with the Colossal Chests,
which is able to perform indexing over its items which allows efficient actions through the capability.