# An Onion Has Layers
The Layer system has a few important purposes in the COG Engine:
1. To hold GameObjects.
2. Update said GameObjects.
3. Handle user generated events.
# Basic Layer
The most basic layer is as follows
```c++
#include <COG/Layering/Layer.h>
class Layer : public COG::Layer{};
```
# GameObjects
The following are suggestions relating to GameObjects
* Store in a layer as a `std::shared_ptr`
* Initialize on attachment
* Destruct on detachment
