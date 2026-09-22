##  Transport layer

At the bottom layer sits the Transport. It's lifetime is strictly tied to the [UBLEScannerSubsytem](Source/BLEForUnreal/Public/BLEScannerSubsystem.h), and is available as long as the Subsystem is alive. Implemented per platform as a [ITransport](Source/BLEForUnreal/Public/IBLETransport.h). This layer is responsible for all the networking code that ties strictly to an OS's API. This layer is completely opaque to the engine user as all communication happens through the systems UObjects:
- [UBLEScannerSubsystem](Source/BLEForUnreal/Public/BLEScannerSubsystem.h)
- [UBLEScanRequest](Source/BLEForUnreal/Public/BLEScanRequest.h)
- [UBLEDevice](Source/BLEForUnreal/Public/BLEDevice.h)

## UBLEScannerSubsystem
This system is accessible to the engine user. And is available for the lifetime of the game. It sits firmly on top of the Transport layer as a delegator of the data received from the transport layer to the engine user.

Exposed to the engine user are:
- Methods
  - StartFilteredScan
  - ConnectToDevice
- Delegates
  - OnDeviceConnected

## UBLEScanRequest
This object is spawned by the UBLEScannerSubsystem and it's purpose is solely the filtering of all incoming device scans and distribute the information to listeners when a correct device has been found.

Exposed to the engine user are:
- Methods
  - StopScan
- Delegates
  - OnDeviceDiscovered
- Variables
  - IsMarkedStale (read-only)

## UBLEDevice
This object is spawned by the UBLEScannerSubsystem. It is the representation of a single bluetooth devices. Subscribing and Unsubscribing from notifications (Metrics) happens through here.

Exposed to the engine user are:
- Methods
  - Disconnect
  - GetDeviceId
  - GetAvailableMetrics
  - SubscribeToMetric
- Delegates
  - OnMetricUpdated
