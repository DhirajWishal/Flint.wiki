`FInstance` object is the base of all the other objects. It holds information about a single API instance and is responsible of the `FDisplay` and `FDevice` object creations.

## Object Reference
```c++
// Doc-implementation
class FInstance {
public:
    FInstance() {}
    ~FInstance() {}
    
    /**
     * Initialize the instance.
     * 
     * @param enableValidation: Whether or not to enable backend validation. We recommend setting it to true in Debug mode but false if in Release as it takes up a lot of performance.
     */
    void Initialize(bool enableValidation) {}

    /**
     * Terminate the instance object.
     * Make sure that all the child objects are terminated before terminating this.
     */
    void Terminate() {}

public:
    /**
     * Create a new display object.
     * 
     * @param extent: The extent of the display.
     * @param pTitle: The title of the display.
     * @return The newly created display object.
     */
    FDisplay CreateDisplay(const Flint::Vector2 extent, const char* pTitle) {}

    /**
     * Create a new device object.
     */
    FDevice CreateDevice() {}
};
```