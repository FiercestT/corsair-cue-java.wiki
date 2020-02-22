All enums contain the static method:
```java
<EnumType> byOrdinal(int ordinal); // Gets the enum value at a certain index.
```

### CorsairError

```java
CE_Success("Success"),
CE_ServerNotFound("Server not found"),
CE_NoControl("No control"),
CE_ProtocolHandshakeMissing("Protocol handshake missing"),
CE_IncompatibleProtocol("Incompatible protocol"),
CE_InvalidArguments("Invalid arguments");

// Method
String getMessage() // Gets the error message.
```

### DeviceCaps

```java
CDC_None, // For devices that do not support any SDK functions
CDC_Lighting; // For devices that has controlled lighting
```

### DeviceType

```java
CDT_Unknown,
CDT_Mouse,
CDT_Keyboard,
CDT_Headset,
CDT_MouseMat,
CDT_HeadsetStand,
CDT_CommanderPro,
CDT_LightingNodePro;
```

### LogicalLayout

```java
CLL_Invalid,
CLL_US_Int,
CLL_NA,
CLL_EU,
CLL_UK,
CLL_BE,
CLL_BR,
CLL_CH,
CLL_CN,
CLL_DE,
CLL_ES,
CLL_FR,
CLL_IT,
CLL_ND,
CLL_RU,
CLL_JP,
CLL_KR,
CLL_TW,
CLL_MEX;
```

### PhysicalLayout

```java
CPL_Invalid,
CPL_US,
CPL_UK,
CPL_BR,
CPL_JP,
CPL_KR,
CPL_Zones1,
CPL_Zones2,
CPL_Zones3,
CPL_Zones4;
```

### LedId

Too many to list.

Prefixes: 
- `CLI_Invalid` = Unknown
- `CLK_*` = Keyboard
- `CLMM_*` = MouseMat
- `CLKLP_*` = Lighting Node Pro?
- `CLM_*` = Mouse
- `CLHSS_*` = Headset Stand
- `CLD_*` = No Idea?
