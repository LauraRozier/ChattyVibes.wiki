[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Actions](https://github.com/thibmo/ChattyVibes/wiki/Actions) / Twitch / Get Channel State

Send a Get Channel State command to the Twitch API.

***
![image](https://user-images.githubusercontent.com/12035362/220203859-3af829b1-928e-44d0-bac6-0ed8d333f0f1.png)

**Inputs:**
1. Flow In [EventFlow]
2. Channel [String] The channel you wish to retrieve the state of.

**Outputs:**
1. Flow Out [EventFlow]
2. Broadcaster Language [String] The language that the broadcaster set for the stream.
3. Room ID [String] The ID of the chatroom.
4. Rituals [Bool] **Deprecated** Whether Rituals is enabled or not.
5. Mercury [Bool] **Deprecated** Whether Mercury is enabled or not. The exact reason for this value existing is unknown.
6. R9K [Bool] Whether R9K, spam mitigation, is being applied to chat or not.
7. Slow Mode [Int] The amount of Slow Mode seconds, -1 when not active.
8. Emote Only [Bool] Whether Emote Only Mode is being applied to chat or not.
9. Followers Only [Float] How long a user needs to be following to chat. -1 minute when not active.
10. Sub Only [Bool] Whether Subscriber Only Mode is being applied to chat or not.
