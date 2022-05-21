## How to use librarys

To use a library you export it

`>>library_here`

and then you can use it by calling its name in init or main

`--main`

`library_here-[Hello][World!]`

## How to make a library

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
libi.getargs(i,2) ```
This gets 2 arguments from "reply-[arr][arr]" and it returns a list like this ["arr","arr"]