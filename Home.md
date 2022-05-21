Welcome to the disclang wiki!

# Setup

You first of all download the compiler from the releases page, then make a new folder somewhere.

The folder should look like this (replit)

![image](https://user-images.githubusercontent.com/67511181/169667989-e10ef666-e64d-4c13-843b-7c0c9af0e954.png)

You can see that it has a src, library, and the compiler. The library has some of the things I made that you can see [here](https://github.com/wellsilver/disclang/tree/main/libaries)

the src folder contains the source, or main.dss

To compile you get the compiler from the [releases](https://github.com/wellsilver/disclang/releases) and run it in the same folder with src and lib, the output file is out.py

# Syntax

Here is some syntax

--<mode> sets mode; import, init, main

:: note

:k[<num>] multi line note

<command>-[<arg>] command

>><name> export a module

## Example

```
--import
>>chat
>>reply
>>activity
>>out
--init
activity-[1][Minecraft]
out-[Started!]
--main
chat-[Hello][World!]
chat-[I like cats!][yo me too]
chat-[uwu][shut]
```