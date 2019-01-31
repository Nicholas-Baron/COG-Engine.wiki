# Description
The base class used for all Events that the Engine generates.
# Usage 
This class is extended, with each child class containing the data that is needed for the particular event.
# API
## `bool handled`
This `bool` is used by the engine to determine if the event should be sent to the next layer. Set to `true` if the event is no longer needed.
## `virtual inline EventType type() const`
Returns the type of event that this event is as an `EventType` enum

**Note**: Most event classes use a `static_type()` method to return their type.
## `virtual const char* name() const`
Returns the name as a `const char*`
## `virtual int category_flags() const`
Returns the `EventCatagory` enum associated with this event
## `virtual inline std::string str() const`
Returns the printable form of the event. This function provides more data about the particular instance. 

**Note**: this function is called for `std::to_string` and `operator<<(std::ostream&, const Event&)`
## `inline operator std::string() const`
This is for `static_cast<std::string>` and returns the same value as `str()`.
## `inline bool in_category(EventCategory category) const`
Checks whether the event is of the category provided.

# Specializations
Specializations aka "downcasting" can be performed through the function template `inline T& event_cast(Event& e)` where T is a derived class of Event.

The following Event types have additional features not found in other events.
## WindowResizeEvent
This event takes two parameters in its constructor: an `unsigned width` and an `unsigned height`.
These can be accessed by the methods `inline unsigned width() const` and `inline unsigned height() const`, respectively.
## KeyEvent
This event is the base for all Key-related events. Each carries the ASCII/UTF-8 key code of the keystroke that created them. It can be access with `inline int keycode() const`. 
### KeyPressedEvent
This event not only has the keycode of KeyEvent, but also has the number of times the key press was repeated, accessible through `inline unsigned repeat_count() const`.
## MouseMovedEvent
This event stores the end position of the mouse from the _top left corner_ of the window in pixels. The vector can be accessed through `inline const Vec2d& position() const`, while the individual values can be accessed through `inline double x_val() const` and `inline double y_val() const`.
## MouseScrolledEvent
This event stores both the x and y offsets for the scroll wheel similar to MouseMosedEvent, replacing both "position" and "val" with "offset".
## MouseButtonEvents
Both MouseButtonPressedEvent and MouseButtonReleasedEvent have the button that was eitier pressed or released accessible through `inline int mouse_button() const`.