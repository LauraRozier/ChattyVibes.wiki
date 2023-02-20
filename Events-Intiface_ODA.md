[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Events](https://github.com/thibmo/ChattyVibes/wiki/Events) / Intiface / On Device Added

Triggered when Intiface detected and added a new device for use with the API.

***
![image](https://user-images.githubusercontent.com/12035362/220210180-43bae1ab-4296-42c9-b736-b8d4fcab0536.png)

**Inputs:**

**Outputs:**
1. Flow Out [EventFlow]
2. Index [UInt] The ID of the added device.
3. Name [String] The name of the added device.
4. Can Vibrate [Bool] Whether or not the device is capable of vibrating.
5. Can Rotate [Bool] Whether or not the device is capable of rotating.
6. Can Linear [Bool] Whether or not the device is capable of linear motion.
7. Can Stop [Bool] Whether or not the device is capable of the STOP command. TODO
8. Can BatteryLevel [Bool] Whether or not the device is capable of responding to the BatteryLevel command. TODO
9. Can RssiLevel [Bool] Whether or not the device is capable of responding to the RssiLevel command. TODO
