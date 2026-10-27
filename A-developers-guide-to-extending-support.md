# Adding support for other Characteristics

## Quick overview
If you're a developer that's in the market for adding support for other characteristics that's entirely possible!

It all starts with implementing the [IBLECharacteristicParser](Source/BLEForUnreal/Public/Parser/IBLECharacteristicParser.h) interface for the specific characteristic. There's a couple methods that you need to implement:
- FString GetServiceUuid()
- Fstring GetCharacteristicUuid()
- TArray<FName> GetSupportedMetrics()
- TArray<FBLEMetric> ParseNotify(const TArray<uint8>& Data)
- TArray<FBLERead> ParseReadRequest(const TArray<uint8>& Data)
- TArray<FBLEWrite> ParseWriteRequest(const TArray<uint8>& Data)
- TArray<uint8> PrepareWriteRequestBuffer(FName WriteName, uint32 Value)
- bool SupportsIndicate() const

To help with implementation there are a couple of macros in the [IBLECharacteristicParser.h](Source/BLEForUnreal/Public/Parser/IBLECharacteristicParser.h) file. These can be used for concise class implementations. The following are available
- READ_ONLY_CHARACTERISTIC_IMPLEMENTATION
- METRIC_ONLY_CHARACTERISTIC_IMPLEMENTATION
- WRITE_ONLY_CHARACTERISTIC_IMPLEMENTATION

They follow the same parameter format
- The Service UUID
- The Characteristic UUID
- The Read, Metric or Write names that are supported by the Parser

## Adding Service and Characteristic UUID + supported metrics

You need to add the UUIDs in the form of a FString in the [BLEGattUuids.h](Source/BLEForUnreal/Public/BLEGattUuids.h) file. Follow the same format as documented in the file 
```C++
/*
 * GATT UUIDs as defined in the 
 * Bluetooth Assigned Numbers Specification 
 * (https://www.bluetooth.com/specifications/assigned-numbers/)
 * These need to fully normalized:
 *  - 128 bits
 *  - Lowercase
 *  - No braces (so no "{xxxx-xxxx}")
 *  - The only shape ever compared internally
*/

namespace BLEGattUuids {

	const FString HeartRateService = FString(TEXT("0000180d-0000-1000-8000-00805f9b34fb"));
	const FString HeartRateMeasurement = FString(TEXT("00002a37-0000-1000-8000-00805f9b34fb"));

}
```

To add the supported Read, Metric or Write names you need to to the [BLENameDefinitions.h](Source/BLEForUnreal/Public/BLENameDefinitions.h) file. In here you can add your new name definitions to the corresponding name space: BLEReadNames, BLEMetricNames or BLEWriteNames. Important is that all names should be unique. Although not strictly necessary it's wise to follow a pattern, the one I've defined is as follows. Take the Fitness Machine Service for example.

```C++
namespace FBLEMetricNames {
    const FName FMSIndoorBikeInstantaneousSpeed = FName("fms.indoorbikedata.instantaneousspeed");
}

namespace FBLEWriteNames {
    const FName FMSCP_TargetPower = FName("fms.cp.targetpower");
}
```

As you can see the names are structured as "{service}.{characteristic}.{metricname}" by keeping this pattern developers can avoid erroneous behavior down the line

## Adding the characteristic to resource creation

Now that we've got the the Service- and Characteristic UUIDs defined as well as the supported names we need to add it to the [ParserFactory](Source/BLEForUnreal/Private/Parser/BLEParserFactory.cpp) so that a created device can instantiate the parser.

This is easily done. Go to the [file](Source/BLEForUnreal/Private/Parser/BLEParserFactory.cpp) and follow the same structure as below.

```C++
// ...

if(DiscoveredServiceUuids.Contains({BLEGattUuids::YourServiceUuid})
{
    ADD_PARSER_IF_SUPPORTED(BLEGattUuids::YourCharacteristicUuid, FYourParserName)
}

// ...
```

After this the parser will be instantiated on a UBLEDevice instance if said device instance implements the specific characteristic.

## My characteristic isn't working?

There's a couple of common user errors that can be made. To trace back what's happening it's always best to start in the parser factory. if you place a breakpoint anywhere in that code you can see whether a characteristic is supported by a device. If you look at the DiscoveredCharacteristicUuids parameter you can find a list of all supported Characteristics by the device you're connecting to

<img width="1453" height="770" alt="ParserFactoryBreakpoint" src="https://github.com/user-attachments/assets/2ff0d0df-97c5-4b3e-81ca-490795d308a4" />

If it's not there the problem is easily solved: The device simply doesn't support that specific characteristic.

If it is there consider looking at the following:
- Do my UUIDs match the format defined in the [BLEGattUuids.h](Source/BLEForUnreal/Public/BLEGattUuids.h) file header exactly
- Am I using the correct UUIDs for the services and characteristics
  - Check the [Assigned Numbers](https://www.bluetooth.com/specifications/assigned-numbers/) document for SIG approved characteristics UUIDs
  - Check proprietary UUIDs

Is the blueprint throwing errors? Invalid objects?
- Are my names matching exactly?
- Am I returning all Write, Metric or Read names I'm supporting in my IBLECharacteristicParser implementation?

Most of the time it is a missed typo or wrong UUID that is causing all these behaviors, so start by looking at any of those
