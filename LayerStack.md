# Description
Stores the arrangement of the layers and handles updating and events.
# Usage
Get the current layer stack by using `LayerStack& layer_stack()` in the `COG_Engine` class.
# API
## `void push_layer(std::shared_ptr<Layer> layer)`
Puts a new layer at the insertion position and moves the insertion point for the next layer to the position after the current one. 
## `void push_overlay(std::shared_ptr<Layer> overlay)`
Puts a new overlay on the top of the stack.
## `void remove_layer(std::shared_ptr<Layer> layer)`
Removes the specified layer and moves the insertion point one back.
## `void remove_overlay(std::shared_ptr<Layer> overlay)`
Removes the specified overlay.
## `begin()`, `end()`
Return the beginning and end iterators, respectively.

