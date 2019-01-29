# Description
Game objects are grouped into layers. This allows a set of game objects to be rendered before another set and also prioritizes certain objects to receive Events.
# Usage
1. Publicly Extend this class
2. `override` whichever function you need
3. Add it to the LayerStack
## Example `Main.cpp`
```c++
#include <COG.h>
class MyLayer : public COG::Layer {
    virtual void on_attach() override {
        info("Attached my layer");
    }
};
int main() {
    COG::COG_Engine cog;
    cog.layer_stack().push_layer(std::make_shared<MyLayer>());
    cog.run();
}
```
# API
## Constructor
The constructor has one parameter: `const std::string& name = "Layer"`. This name is accessible as a protected variable `std::string debug_name`.
## virtual Destructor
## `virtual void on_attach()`
This function is called when the layer is loaded "attached" onto the stack.
## `virtual void on_detach()`
This function is called when the layer is removed "detached" from the stack.
## `virtual void on_update()`
This function is called every frame update (~60 times per second)
## `virtual void on_event(Event& e)`
This function processes all events for this layer.
### Example
This `on_event` function prints 0 for left clicks and 1 for right clicks.
```c++
virtual void on_event(COG::Event& e) override {
    if(e.type() == COG::EventType::MousePress) {
        const auto& mp = COG::event_cast<COG::MouseButtonPressedEvent>(e);
        info(mp.mouse_button());
        e.handled = true;
    }
}
```