# How to use librarys

To use a library you export it after downloading to the "lib" folder

`>>library_here`

and then you can use it by calling its name in init or main

```
--main
library_here-[Hello][World!]
```

# Libraries

To use a from here library, get the python file for the library from [here](https://github.com/wellsilver/disclang/tree/main/libaries) and place it in the "lib" folder

## Activity

The activity library is used during init mode and can change your activity

Currently the only activity working is "playing" (1)

Here is how its used

```
--import
>>activity
--init
activity-[1][Minecraft]
```
## Chat
The chat library is rather simple, it lets you reply (via a chat) to the user.

There are 2 arguments, the first argument is what it will reply to, the second will be what it replies with

so in this example it will respond to "hello" with "world"
```
--import
>>chat
--init
--main
chat-[Hello][World!]
```
# How to make a library

Let me put something out of the way first, this is a bad explanation as I'm bad at explaining so go to the example and read the pre-existing libraries I made

To make a library its pretty simple, you make a python file like this...

```
def main(i):
  return "print('lol')"
```
The 'i' variable is the entire command

So if the file was named reply.py "i" would look like this "reply-[hh][hh]"

## libi

Scared? Dont worry, in the [libraries folder](https://github.com/wellsilver/disclang/tree/main/libaries) there is a libi.py that people are recommended to use, you can import this libi .py like this

```
import lib.libi
```

And you can use libi like this

```
libi.getargs(i,2) 
```
This gets 2 arguments from "reply-[arr][arr]" and it returns a list like this ["arr","arr"]

## example

Wich means we can use libi like this (out.py)

```
import lib.libi
def main(i):
  a=lib.libi.getargs(i,1)
  return f"  print('{a[0]}')"
```
So let me explain this, it first imports libi, then makes a function called "main" (required) that uses libi to get 1 argument from the command then it returns a print function.

This is how the example is used in our script

```
--import
>>out
--init
out-[Started!]
--main
out-[Something is there!]
```

