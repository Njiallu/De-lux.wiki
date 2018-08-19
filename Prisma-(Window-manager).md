<h1 align=center>Prisma</h1>

---

- ### [Modes](#2-modes)
   - #### [Floating](#1-floating)
   - #### [Tiled](#2-tiled)
- ### [Bindings](#bindings-1)
- ### [Configuation](#configuration-file)

---

### 2 Modes:
Any of those modes could be turned as a default by the user but system default will be floating.  
   In that path the modes are set by group
   1. #### Floating  
      There will be a floating mode in which you would be able move a window freely in the workspace. If you wish to put the window in another workspace, bindings, mouse interactions and touch interactions (that are likely to resemble the mouse interactions by default) would permit that. to be noted that a window floating outward of the workspace would not be fully rendered or even rendered at all.  
      * Dynamic window size.  
         The size of a window could be changed in conjunction with other actions.
      * Groups.
      There should be a grouping system based on relative spacial positioning and cardinal positions slaving.
   2. #### Tiled  
      There will be a tile grid and on which windows can be layed down.  
      This is still to be determined if you should be able to make L shaped assignations but whatever.
   It's not really needed but this should be discussed as a core feature as it will define a great part of the code architecture.
      * Dynamic grid based tiling.  
         There is a dynamic grid that parts of it are assigned to certain windows to display.  
         There could be manual tiling or auto tiling on the windows.  
         One of the modes could be a full-screen tiling and the other a minimal size tiling.
      * Groups.  
         There should be a grouping system based on relative tile positioning and cardinal positioned tiles window slaving.
      * Overlap.  
         Tiling overlap should be possible with the groups feature as long as this is not the same group.
	 
### Bindings:

This will discuss what should be considered as a binding and what those are bound to do.

* Bindings would be anything related to HMI peripherals:
   * Keyboard
   * Mouse
   * Screen
   * Touchscreen
   * Controller
   * etc...
   But we will only support the first 4s.
* Bindings would have combinations that will be attributed to actions that the window manager can do.  
   For example pressing the `q` key while swiping right with the touch pad would be closing a window.
* There could be any amount of binding for the same action.
* The same binding on different actions is totally acceptable.

## Configuration file

```
Soon. When it'll be codded.
```