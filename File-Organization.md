*Layout may change in future revisions without warning!*

* **main.cpp** - calls the real main function in **covert.cpp**
* **covert.[cpp|h]** - creates the singletons, initializes SDL, and contains the main loop, including key polling and delays
* **types.h** - custom enumerations, structures, and type definitions for this engine, including all game screens
* Folders
    * **disk/** - anything related to disk I/O (loading, saving, importing artwork/content) should go here
    * **gameplay/** - variable generators (e.g. for case data), game logic, and the state machine
    * **gfx/** - graphics format converters
    * **gui/** - defines and draws the fonts and GUI elements for each game screen
    * **minigame/** - contains (mostly) self-contained mini-games, although other classes (GUI, GameState, PicLoader, MainChar, etc.) need to be accessible
    * **sound/** - anything related to music, sound effects, and interacting with the audio hardware


