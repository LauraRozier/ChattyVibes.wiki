***
[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Actions](https://github.com/thibmo/ChattyVibes/wiki/Actions) / Intiface / Send Rotate Command
***

Send a rotate command to an Intiface connected device.

![image](https://user-images.githubusercontent.com/12035362/220199724-0a4a6d07-9ab2-4309-b68b-47f366b8fc29.png)

**Inputs:**
1. Flow In [EventFlow]
2. Device ID [UInt]
3. Level [Float] Clamped between 0.0 and 1.0
4. Clockwise [Bool]
5. Duration in Miliseconds [Int]

**Outputs:**
