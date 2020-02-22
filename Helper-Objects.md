### DeviceInfo Object

```java
// Constructor

DeviceInfo(CorsairDeviceInfo) // Uses JNA DTO object as constructor parameter.

// Getter methods.

DeviceType getDeviceType() // Gets the DeviceType of the current Device.

String getModel() // Gets the device model as a String.

PhysicalLayout getPhysicalLayout() // Physical layout of the keyboard or mouse.

LogicalLayout getLogicalLayout() // Logical Layout of the keyboard as set in CUE settings.

int getCapsMask() // Mask that describes device capabilities, formas as logical 'or' of CorsairDeviceCaps enum values.

boolean hasCapability(DeviceCaps) // Does the device support capability for the specified DeviceCaps.
```

### LedColor Object

```java
// Constructors

LedColor(CorsairLedColor) // Uses JNA DTO object as constructor parameter.

LedColor(LedId id, int r, int g, int b)

LedColor(LedId id, java.awt.Color color)

LedColor(LedPosition ledPosition, int r, int g, int b)

LedColor(LedPosition ledPosition, java.awt.Color color)

LedColor(int ledId, int r, int g, int b)

LedColor(int ledId, java.awt.Color color)

// Getter and Setter methods. Each method is independent comma separated. Parameter is of type.

int getLedId(), getR(), getG(), getB() // Note: RGB are 0-255.

void setLedId(int), setR(int), setG(int), setB(int) // Note: RGB are 0-255.
```

### LedPosition Object

```java
// Constructor

LedPosition(CorsairLedPosition) // Uses JNA DTO object as constructor parameter.

// Getter and Setter methods. Each method is independent comma separated. Parameter is of type.

LedId getLedId(); // Gets the LedId of the key.

void setLedId(LedId)

double getTop(), getLeft(), getWidth(), getHeight() // Position of the key in mm.

void setTop(double), setLeft(double), setWidth(double), setHeight(double)
```
