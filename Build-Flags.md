There are currently at least two preprocessor macros that change which files are included and the inner workings of some functions. They are defined by CMake as part of **CXX_FLAGS**:

## `PLACEHOLDERS`

    - replaces any image call with a single-pixel placeholder stretched to the same image dimensions as the original call

## `NO_SDL`

    - omits all SDL library include statements
    - bypasses some SDL function calls
    - replaces remaining called SDL functions with dummy or replacement functions. For instance, the call to render text will instead output the text string to **stdout**.

-----

This can greatly simplify development. One no longer needs to worry about memory leaks due to incomplete/improper SDL implementation. It is possible to see the game state machine progression with no delays and without needing to install libraries. (This is particularly nice on Windows Subsystem for Linux if the developer has not installed WSLg, the graphics subsystem.) Until animations are correctly implemented and picture data are stripped, placeholders are good for ensuring the eventual pictures will be correctly aligned.

An example of the full engine output (to **stdout**) while working on the game state machine is shown:

```
Image placeholders are enabled.
SDL functions are bypassed.
 [ Splash1 ]
Covert Action
-----
 [ Splash2 ]
Credits
-----
 [ BeginMenu ]
<img subst>
Do you want to...
 Create a New Character
 Load a Saved Game
 Practice a skill
 Review Hall of Fame
-----
Leaving menu, choice 0 active.
 [ NewCharacter ]
-----
 [ NewCharacter ]
-----
 [ NewCharacter ]
-----
 [ NewCharacter ]
-----
 [ SkillUpgrade ]
-----
 [ Chief ]
<img subst>
Chief says ...
-----
 [ MastermindLineup ]
Max, I'm sure you recognize the head of
the TODO among these faces
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
<img subst>
-----
 [ Chief ]
<img subst>
Chief says ...
-----
 [ ShowNewClues ]
```

At this point in development, The _ShowNewClues_ screen exits. The next steps would be: Ensure **gamestate.cpp** has all of the possible next states and the conditions (menu item selected, availability of clues, mini-game outcome, etc.) for reaching each state. Some of these conditions are enumerated in **types.h** and let the engine display the CIA Chief using the correct text and next screen shown after a key is pressed. The dialog type (also in **types.h**) is defined in **gui.cpp** along with all of the UI elements that need to be rendered on a given screen. For the revision built in the example, the key handler is in **covert.cpp** and would possibly need extending to handle new interaction methods e.g. four-direction selection on the _MastermindLineup_ screen. Since the key handler is only built in SDL at this point, the default menu item is selected for each menu.