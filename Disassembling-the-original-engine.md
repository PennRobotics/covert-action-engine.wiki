## Tools

Trying **dosbox**, **dosbox-staging**, and **dosbox-x**, it seems the best debugger support for Linux is available on **dosbox-x**.

Comparing **ghidra** and **rizin**/**cutter**, there are a few deficiencies in **ghidra** when disassembling DOS programs. A mix of both programs is recommended, as one program may have strengths over the other. With **ghidra**, it is extremely helpful to find some scripts that will automatically annotate DOS calls, including disk I/O and memory allocation. The layout of the original program (multiple .EXEs with save data and resources in separate files) should make it easier to determine what each function does based on how disk access occurs.

These programs are ultimately force multipliers. Using the disassembler (plus a library/interrupt reference), it should become easier to determine where each screen drawing function returns to its caller, where the key handler returns to its caller, and where the timer waits until the next significant piece of logic. The debugger can be used to break at an unidentified address after a known function's return, where a memory dump and register/stack views can provide insight into what the function probably does based on the function contents itself as well as what happened immediately before the break occurred. Having the actual program state lets you rename variables in the source more intuitively, which should then help you figure out what each function does. Having just one or two named functions inside of an unidentified function should make it much easier to determine the purpose of the unidentified function, which should make it easier to set new breakpoints.

The last piece of the puzzle is knowledge of the file formats, which is somewhere between a tool and a technique. Others have detailed how picture data and case data are stored exactly. Once the load function is found, it should not be difficult to figure out which variables/data addresses are assigned with this info.

## Techniques

In short: try to isolate the game logic from the subsystem calls (timer, sound, graphics, input, etc.) using breakpoints and decompiled source code, set breakpoints to skip to the desired section, improve the source code, rinse and repeat.

-----

If you try to single-step through the program, you will trudge through a _lot_ of assembly until something significant happens, such as waiting for a timer interrupt, copying a **.PIC** file to memory and then decoding it to pixel values, generating a random number for each actor or clue in a case, looking up MIDI data and piping it to the selected sound device, checking that a variable does not leave its expected range after an input, determining the next screen, copying a font array for each printed character, and so on. Much of this assembly is padded by copying from one register to another or pushing/popping the stack or maybe even a NOP here or there.

Ultimately, it will speed up understanding of each logic component if the beginning and end of each "process" (main timer, key handler, drawing, rendering) can be identified. Then, a breakpoint can be set at the end so that the debugging user can skip the tedious machine code and jump into a significant piece of logic.

At the same time, having the decompiled source open will let a developer see which variables are about to be manipulated. After pinning down the start address of a specific code segment (e.g. the typewriter screen), the same code location and .data references can be browsed in the decompiler window. For instance, before the graphics functions are called, there would be a `CONCAT(...)` function to build the string that will appear on screen using the linked clue data and the flags dictating which clue connections are visible. The first steps would be to rename all of the anonymous string variables going into the concatenation function to something like `var5_probably_clue_string_snippet`.

Pattern recognition will be helpful, since the decompiler tends to write excessively verbose code. I think I found something similar to `memcpy`, but it appears in the code as (and this is _only_ from memory, so potentially inaccurate):

```c
uVar5 = param3;
for (iVar3 = param5; iVar3 != 0; iVar3 = iVar3 + -1) {
    uVar4 = uVar5;
    uVar5 = uVar5 + 1;
    uVar7 = uVar8;
    *uVar4 = *uVar7;
    uVar8 = uVar8 + 1;
}
```

It seems this is probably equal to (if parameters are renamed):

```c
memcpy(toaddr, (const void *)&uVar8, len);
```

Further complicating things? *Ghidra* does not pick up every code segment, sometimes one or two local data bytes are stuffed between functions, and DOS instructions are variable length. It becomes a bit tricky figuring out where to manually decompile an unidentified machine code segment. It will help to be able to quickly identify code that looks valid e.g. assigns a few variables, maybe calls a function, has flow control, does something meaningful with each variables, and then returns something expected. It shouldn't be the case that the code needs lots of complicated instructions (those with 4, 5, 6+ bytes per operation), and you probably wouldn't start a function on the machine code 0x00.

### Disk and memory I/O

It's possible I am mistaken, but after a first glance through the source, it seems a lot of variables will be saved directly into DOS memory and then accessed by another executable a la `*(int *)0x026e = iVar8;` or `puVar3 = *(unsigned int *)0x02aa;`. It will become important to figure out the purpose of each variable and create a table with the plain text description of every value passed this way via memory.

One small note: There should not be many instances of writing to a file. In fact, I'd only expect this to happen in the save dialogs. By finding the DOS calls for file writing, it should be trivial to create a landmark for starting serious decompilation: This is the save function. Since others have already documented the format of this file to a small degree, it might be possible to start figuring out where each detail lives in memory. If numerical rank is always stored at offset X, check where the file write occurs to offset X.

Once this is done, maybe it's not so difficult to find the load function. While there are probably many calls to file read, only a few should assign the file contents to many different variables: the character load info and the crime files.

At this point, I would try to figure out the entry point for each mini-game. It seems that each is a self-contained executable that will pass information by storing into shared DOS memory. This also means each executable should be loaded into memory and then the one-two punch occurs, of loading the stack pointer, and then running the entry function. The other option is that DOS handles this execution by something like `system('BUG.EXE');`. I don't know the DOS equivalent of `system()` or `fork()` / `exec()`, but it's possible these would compile to the same thing in the end. However, I think I recognized the first method while browsing the disassembled code.

I also wonder if there would be some utility in making a dump executable and if there are any methods used by Microprose to detect tampering with the original game files. It seems this would be a lot of work (locating a similar/same version of the C compiler, creating code to output to whatever DOS uses as **stdio**) when one could just locate the external executable call and dump the memory contents using the debugger.

Locating the random number generator (RNG) should be extremely helpful. This could be an anchor in many of the other functions. Imagine setting a breakpoint on the shoot key during the combat mini-game. If you already know the RNG function call, it should be easy to scroll through the functions called after the breakpoint and see the logic determining if a target is in your line of sight and what variable is used to determine your accuracy over time (as this will be compared to a random number to determine whether the target is hit).

Notably, crime data is discoverable in several of the mini-games. Either simple references to crime data are passed in memory or entire strings are loaded at the beginning of the case (which could then be dumped whenever) and some combination of flags and threshold values are passed between the game and the mini-game, such as likelihood of a mastermind clue snippet being photographed or that the recruiting city of a specific agent was discovered. Unfortunately, the crime data lives in files which are imported into memory. It would be much easier if this existed as a string table at the end of the game executable, since the decompiler would then automatically list references to each string. Oh well...