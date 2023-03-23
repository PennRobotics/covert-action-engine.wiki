One detail that became clear after compiling for MSVC is that the code needs to be carefully checked that it exits properly and clears all allocated memory.

At one point very early in development, I ran `valgrind --leak-check=full --show-leak-kinds=all ./covert-action-engine` on a build compiled without SDL and found that six calls to a standard library allocator (often *vector*, it seems) in `agent_gen()` were still reachable after the program exited.

Outside of an IDE, simply navigate to the source root folder and run `grep -Hrn agent_gen` (or `rg agent_gen` if Ripgrep is installed):

```text
src/gameplay/agentgenerator.cpp
5:7:Agent agent_gen() {

src/gameplay/agentgenerator.h
7:7:Agent agent_gen();

src/covert.cpp
25:14:extern Agent agent_gen();
68:13:Agent q = agent_gen();
```

Interestingly, there are six blocks reported but one call to `agent_gen()`. Checking _Agent_ (a _struct_), there are 5 _vectors_ and 1 _string_. It seems the variable `q` only needs to be cleared before the program ends.

The first try to resolve this was to create a _unique_ptr<Agent>_, but this doesn't seem to work well with a _struct_. It's possible _Agent_ needs to be converted to a _class_. After reading a [Stack Overflow discussion](https://stackoverflow.com/questions/7609981/possible-memory-leak-with-malloc-struct-stdstring-and-free) about how classes and structs are essentially the same in C++, it is clear that somehow the default destructor for the struct needs to clear the memory for each of the containers inside. There's also some discussions about how `shrink_to_fit()` for the containers does not reliably clear the memory although it maybe should.

So then I tried using a pointer and `::new` and explicitly calling the destructor. Boy, what a mistake! **9 bytes in 6 blocks** quickly shifted to **201 bytes in 7 blocks**.

The next plan is to convert _Agent_ to a _class_, then use a destructor which swaps each vector with an empty vector and clears any string. However, after doing this, the memory still is accessible in Valgrind.

This leak will have to stay for a little while until I figure out exactly the best way to use containers to create and cross-reference all of the agent data.