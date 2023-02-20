# Enum/CommercialLength
***
[Home](https://github.com/thibmo/ChattyVibes/wiki/Home) / [Enum](https://github.com/thibmo/ChattyVibes/wiki/Enum) / CommercialLength
***

Used for Twitch, indicates how long the commercial break should last for.

## Possible values

* Seconds30
* Seconds60
* Seconds90
* Seconds120
* Seconds150
* Seconds180

## Input Node

The input node provides a constant value input that can be used by compatible nodes to set their respective value.

![image](https://user-images.githubusercontent.com/12035362/220135654-32b0df73-78fc-49b0-a651-cd54b918e2f7.png)

**Inputs:**

**Outputs:**
1. Output Value [Enum(CommercialLength)]

## Display Node

The display node provides a way to show the current value of a value flow.

![image](https://user-images.githubusercontent.com/12035362/220136094-65bc9d23-c1f0-4d68-be49-b35b94c78a18.png)

**Inputs:**
1. Input Value [Enum(CommercialLength)]

**Outputs:**
1. Output Value [Enum(CommercialLength)]