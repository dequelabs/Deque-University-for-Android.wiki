Security considerations for Attest for Android are pretty basic. The service and library are both designed to be used in a local environment. Security considerations and requirements are different depending on whether you're using our Java Library or the on Device Accessibility Service.

In both cases:

* We don't ship data anywhere.
* No external calls are required to do testing.
* **Java Library**: No external calls required at all.
* **Android Service**: Must connect to a validation server once per month to validate license.

### Special Accessibility Service Considerations

The Accessibility Service allows users to use a browser like environment to facilitate manual testing and debugging. This service utilizes TCP Communication. This service gets access to screen content. The service is designed to utilize TCP Communication over USB, however, it is possible for users on local wifi to get access to this information. The simplest solution for super secure conscious individuals is to turn off WiFi on the device while the Service is on OR to use the service in an emulator on their device, in which case, only local connections are supported.