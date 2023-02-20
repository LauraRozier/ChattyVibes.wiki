[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Actions](https://github.com/thibmo/ChattyVibes/wiki/Actions) / Twitch / Followers Only Mode

Send a Followers Only Mode command to the Twitch API.

***
![image](https://user-images.githubusercontent.com/12035362/220203357-64223e3a-36b1-4e93-9d37-92f4d97525a6.png)

**Inputs:**
1. Flow In [EventFlow]
2. Channel [String] The channel you wish to apply the Followers Only Mode setting to.
3. Enabled [Bool] Whether or not the mode is active.
4. Days [Int] The number of days the mode should be active for. The total value of (Days + Hours + Minutes) must me lower then or equal to 90 days.
5. Hours [Int] The number of hours the mode should be active for.  The total value of (Days + Hours + Minutes) must me lower then or equal to 90 days.
6. Minutes [Int] The number of minutes the mode should be active for.  The total value of (Days + Hours + Minutes) must me lower then or equal to 90 days.

**Outputs:**
