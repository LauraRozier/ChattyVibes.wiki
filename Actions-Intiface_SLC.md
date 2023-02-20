# Actions/Intiface/SendLinearCommand
***
[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Actions](https://github.com/thibmo/ChattyVibes/wiki/Actions) / Intiface/SendLinearCommand
***

Send a linear, as in up and down motion, command to an Intiface connected device.  

![image](https://user-images.githubusercontent.com/12035362/220199020-adda89d4-40aa-44a2-8fc7-aacf64c2515b.png)

**Inputs:**
1. Flow In [EventFlow]
2. Device ID [UInt]
3. Stroke Count [Int]
4. Down Travel Time [UInt]
5. Up Travel Time [UInt]
6. DownPos [Float] Clamped between 0.0 and (UpPos - 0.1)
6. UpPos [Float] Clamped between (DownPos + 0.1) and 1.0

**Outputs:**
