The CueSDK class is the main way of controlling your devices.

### Creating the Object

```java
CueSDK cue = new CueSDK(true);
```

#### Constructor
```java
CueSDK(boolean exclusiveLightingControl) // Creates a CueSDK with exclusive lighting control enabled or disabled.
CueSDK() // Creates a CueSDK in shared lighting mode (CueSDK(false)).
```
Exclusive lighting control indicates whether you want the effects to take place with others (false) or to stop all other effects for your program (true).

### CueSDK Methods
```java
int getDeviceCount() // Gets the number of connected devices compatible with the Corsair CUE SDK.

DeviceInfo getDeviceInfo(int deviceINdex) // Retrieve information about a connected device at its index.

List<LedPosition> getLedPositions() // Gets a list of available LED positions, including their id and physical properties.

void setLedsColors(Collection<LedColor> ledColors) // Set the color af several LEDS at the same time.

void setLedColor(LedColor ledColor) // Set the color of a single LED.

java.awt.Color getLedColor(LedId ledId) // Get the color of a specific LED.