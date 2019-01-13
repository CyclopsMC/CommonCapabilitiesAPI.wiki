As of CommonCapabilities 2.0.0, _IngredientComponent_ was introduced as an abstraction layer over "ingredients" such as  _items_ and _fluids_. It offers a way to interact with any kind of ingredient in a generic way, and new types of ingredients can simply be added by implementing a couple methods.

# Basics

Each [`IngredientComponent`](https://github.com/CyclopsMC/CommonCapabilitiesAPI/blob/master-1.12/ingredient/IngredientComponent.java) represents a type of ingredient. By default CommonCapabilities will provide instances for items (`IngredientComponent.ITEMSTACK`), fluids (`IngredientComponent.FLUIDSTACK`) and energy (`IngredientComponent.ENERGY`).

## Parameters

According to the Java class, each ingredient component has two parameters: `T` and `M`.
`T` represents the type of _instances_, for example, `ItemStack` or `FluidStack`.
`M` represents the type of [_match condition_](#match-conditions), an object that is used internally to compare different instances by, for example `Integer` or `Boolean`.

## Registry

All ingredient components are available in an `IForgeRegistry` (`IngredientComponent.REGISTRY`), so that new ingredient components can be registered using Forge's registry events.

# Match Conditions

TODO
