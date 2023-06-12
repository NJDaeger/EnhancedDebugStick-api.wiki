There is probably only one way that 99% of people are going to interact with this API, with that being said, I am just going to cover that single way, and if other people need to accomplish a more complex operation, contact me in the discord [here](https://discord.gg/23vGP8y)

-----

Im going to split the events up by the Debug mode they are associated with.

# Classic Debug Mode Events

### PropertyChangeEvent
This event is fired when the selected property changes to another property. For instance, if you currently have `age` selected as the property you are currently modifying, and you left-click the block to select the next property, `waterlogged` for instance, this event will fire.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/PropertyChangeEvent.java

### ValueChangeEvent
This event is fired when the value of the currently selected property changes to the next available value. For instance, if `age` is selected and is currently `0`, when you right-click this block, the property will shift to the next value of 1.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/ValueChangeEvent.java

# Freeze Debug Mode Events

### FreezeBlockEvent
This event is fired when a block becomes frozen when right-clicked with the Freeze debug mode enabled.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/FreezeBlockEvent.java

### UnfreezeBlockEvent
This event is fired when blocks are unfrozen - regardless if there are 0 or 100 blocks, this event will be fired. It is NOT fired for every block, it is fired when the user left-clicks air. So if there are 10 blocks frozen, the `getUnfrozenBlocks()` function will return those 10 unfrozen blocks.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/UnfreezeBlockEvent.java

# Copy Debug Mode Events

### CopyPropertyEvent
This event is fired when the user left-clicks a block to copy properties. Fires regardless if the block has properties or not.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/CopyPropertyEvent.java

### PastePropertyEvent
This event is fired when the user right-clicks a block to paste the properties from their clipboard onto the other block.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/PastePropertyEvent.java

### MeshedPropertySendEvent
This event is fired when the user is sent the list of properties when looking at a block (aka, when the actionbar of green/gray/red values is sent to the user when the copy mode is enabled). This event doesn't have the functionality to change every bit about the actionbar being sent, but it does allow the editing of properties before anything is done with them.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/MeshedPropertySendEvent.java

-----

# Broad Events (events that overlap in debug mode)

# PropertySendEvent
This event is fired when a block has its property list sent to a player. This specifically only fires for the ClassicDebugMode and the CopyDebugModel.

Source: https://github.com/NJDaeger/EnhancedDebugStick-api/blob/main/src/main/java/com/njdaeger/enhanceddebugstick/api/event/PropertySendEvent.java
