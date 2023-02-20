[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Actions](https://github.com/thibmo/ChattyVibes/wiki/Actions) / Twitch / Slow Mode

Send a Slow Mode command to the Twitch API.  
**NOTE:** The total value of (Days + Hours + Minutes) must me lower then or equal to 1 day.

***
![image](https://user-images.githubusercontent.com/12035362/220207897-09c36870-c0f7-4b7d-9ba4-8f1720be0f35.png)

**Inputs:**
1. Flow In [EventFlow]
2. Channel [String] The channel you wish to set the Slow Mode for.
3. Enabled [Bool] Whether or not Slow Mode should be enabled.
4. Days [Int] The number of days between messages.
5. Hours [Int] The number of hours between messages.
6. Minutes [Int] The number of minutes between messages.

**Outputs:**
