This file provides some functions for toggling fullscreen mode.

# File: fullscreen.js

This file contains the following functions:

* InitiateFullscreen() - Starts up the fullscreen stuff, which handles the many different browser implementations.
* ToggleFullscreen() - Toggles fullscreen on and off, however can only be called from user-input callback, because browsers does not allow any other type of behavior.