# Overview
The transport layer is a completely opaque layer to the engine user. **At no point** should the engine user be held responsible for any of it's inner workings or threaded behaviors. Nor should the Transport layer ever bleed OS specific idioms through.

# Guiding principles
To enforce clear distinction there are some guiding principles when designing the transport layer for a platform

## Threading
As it is very likely that the platform API uses some sort of concurrency to communicate the state of devices we adhere to some basic principles:

**The transport layer is responsible for marshalling any data from OS threads over to the Unreal game thread**

Before any delegates are called or the data from a OS thread is used by the system it should be correctly marshalled over to the game thread, an example is below, pay specific attention to the AsyncTask (an Unreal native function)
```c++
SomeOSScanObject.Finished([]() {
	// we're on the OS thread now

	FString DeviceId;
	TArray<FString> AdvertisedServices;
	
	// Gather information

	// Make sure the resources are marshalled to the game thread
	AsyncTask(ENamedThreads::GameThread, [DeviceId, AdvertisedServices = MoveTemp(AdvertisedServices)](){
		// This is executed at some point in a frame's lifecycle when the game thread pumps it's task graph queue.
		// Meaning, at this point we're on the game thread
		OnDeviceFound().ExecuteIfBound(DeviceId, AdvertisedServices);
	});
});
```

