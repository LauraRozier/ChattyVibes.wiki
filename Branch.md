***
[Home](https://github.com/thibmo/ChattyVibes/wiki) / Branch
***

This category consists of two types, `Branches` and `Choices`.

## Branch

A Branch-node takes one condition input and one value input, depending on the condition the input value will be sent to either output `True` or `False`.

![image](https://user-images.githubusercontent.com/12035362/220131387-87ab063e-16e5-4a46-931a-ea24964ec2ca.png)

**Inputs:**
1. Condition [Bool]
2. Value [Node Type]

**Outputs:**
1. True Output [Node Type]
1. False Output [Node Type]

## Choice

A Choice-node takes one condition and two value inputs, depending on the condition one of the value paths will be enabled, allowing the input value to pass through to the output.

![image](https://user-images.githubusercontent.com/12035362/220131511-d947c9ec-7ea9-4a87-ab3b-6fef68cadc20.png)

**Inputs:**
1. Condition [Bool]
2. True Input [Node Type]
3. False Input [Node Type]

**Outputs:**
1. True Output [Node Type]
1. False Output [Node Type]
