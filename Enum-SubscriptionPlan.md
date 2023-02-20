# Enum/SubscriptionPlan
***
[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Enum](https://github.com/thibmo/ChattyVibes/wiki/Enum) / SubscriptionPlan
***

Used for Twitch, indicates what tier a subscription is.

**Possible values:**
* NotSet
* Prime
* Tier1
* Tier2
* Tier3

## Input Node

The input node provides a constant value input that can be used by compatible nodes to set their respective value.

![image](https://user-images.githubusercontent.com/12035362/220136653-8a46b56b-d89d-4a45-bfbf-1e9387cebf06.png)

**Inputs:**

**Outputs:**
1. Output Value [Enum(SubscriptionPlan)]

## Display Node

The display node provides a way to show the current value of a value flow.

![image](https://user-images.githubusercontent.com/12035362/220136712-381bad6b-31f4-4286-b966-0be6d57d0362.png)

**Inputs:**
1. Input Value [Enum(SubscriptionPlan)]

**Outputs:**
1. Output Value [Enum(SubscriptionPlan)]