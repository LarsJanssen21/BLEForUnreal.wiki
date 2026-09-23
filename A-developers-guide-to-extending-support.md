# Adding support for other Characteristics

## Quick overview
If you're a developer that's in the market for adding support for other characteristics that's entirely possible!

It all starts with implementing the [IBLECharacteristicParser](Source/BLEForUnreal/Public/Parser/IBLECharacteristicParser.h) interface for the specific characteristic. There's a couple methods that you need to implement:
- FString GetServiceUuid()
- Fstring GetCharacteristicUuid()
- TArray<FName> GetSupportedMetrics()
- TArray<FBLEMetric> Parse(const TArray<uint8>& Data)

Alongside this you need to add the Service and Characteristic UUIDs as well as the metrics you are going to output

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

## Adding the characteristic to resource creation

Once the IBLECharacteristicParser is implemented we need to add it to the [ParserFactory](Source/BLEForUnreal/Private/Parser/BLEParserFactory.cpp) so that the resource creation can consume it

```C++
TArray<TUniquePtr<IBLECharacteristicParser>> CreateParsersForServices(
	const TArray<FString>& DiscoveredServiceUuids)
{
	TArray<TUniquePtr<IBLECharacteristicParser>> Result;

	if (DiscoveredServiceUuids.Contains(BLEGattUuids::HeartRateService))
	{
		Result.Add(MakeUnique<FHeartRateParser>());
	}

	return Result;
}
```

