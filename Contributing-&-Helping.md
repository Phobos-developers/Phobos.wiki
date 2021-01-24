This page describes how to help or contribute to Phobos and all the different ways to do so.

## How to contribute to Phobos

Engine modding is a complicated process which is pretty hard to pull off, but there are also easier parts which don't require mastering the art of reverse-engineering or becoming a dank magician in C++.

### Research

You can observe how the stuff works by using the engine and note which other stuff infliuences the behavior, but sooner or later you would want to see the innards of that. This is usually done using such tools as disassemblers/decompilers ([IDA](https://www.hex-rays.com/products/ida/), [Ghidra](https://ghidra-sre.org/)) to decipher what is written in the binary (`gamemd.exe` in case of the binary) and debuggers ([Cheat Engine](https://www.cheatengine.org)'s debugger is pretty good for that) to trace how the binary works.

> Assembly language and C++ knowledge, understanding of computer architecture, memory structure, OOP and compiler theory would certainly help.

### Code development

When you found out how the engine works and where you need to extend the logic you'd need to develop the code to achieve what you want. This is done by declaring a *hook* - some code which would be executed after the program execution reaches the certain address in binary. All the development is done in C++ using [YRpp](https://github.com/Phobos-developers/YRpp) (which provides a way to interact with YR code and inject code using Syringe) and usually [Visual Studio 2017](https://visualstudio.microsoft.com) or newer.

> You'd benefit from C++ experience, knowledge of programming patterns, common techniques etc. Basic assembly knowledge would help to correctly write the interaction with the memory where you hook at.

### Testing

This is a job that any modder can do. Look at a new feature or a change, try to think of all possible cases when it can work differently, try to think of any possible logic flaws, edge cases, unforeseen interactions or conditions etc., then test it according to your thoughts. Any bugs should be reported to issues section of this repo, if possible.

> Knowledge on how to mod YR is the only requirement to do this, but having an inquisitive mind, beingh attentive to details would also help.

### Writing docs

No explanation needed. If you fully understand how some stuff in Phobos works you can help by writing a detailed description in this wiki, or you can just improve the pieces of wiki you think are not detailed enough.

> OK English grammar and understanding of docs structure would be enough.

### Providing screenshots/gifs/videos to showcase features

Those would be used in docs and with a link to the respective mod as a bonus for the mod author. To record gifs you can use such apps as, for example, [GifCam](http://blog.bahraniapps.com/gifcam/).

> Please, provide screenshots, gifs and videos in their natural size and without excess stuff or length.

## Monetary support

You can also support us financially by using sponsor button at the top right of this repository. You will certainly be recognized as a valueable supporter. Every dollar helps our motivation :)