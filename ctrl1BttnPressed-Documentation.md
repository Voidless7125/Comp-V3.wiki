## ctrl1BttnPressed()

### Description
This function checks for button presses on the primary controller and returns the button pressed and its duration.

### Example
```cpp
auto [button, duration] = ctrl1BttnPressed(); 
// OR!
std::string buttonPressed = std::get<0>(ctrl1BttnPressed());
```

### Return Value
- Returns a pair containing the button pressed and the press duration.

### Notes
- An error message is logged if the robot is in competition mode. (This function is not designed for being used in competition, instead at startup)
