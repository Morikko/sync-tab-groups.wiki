## How to Activate
It is only supported in Firefox and is disabled by default. To enable it, visit `about:config` and set `extensions.webextensions.tabhide.enabled` to true

## Behavior
- Use Hidden Behavior only in one window, else hidden tabs could be closed when you close a window 
- Not hiddenable tabs are closed
- If an hidden tab is missing, open it as a new tab
- Only available from FF59
- Not optimize for speed, BETA version
- All hidden tabs not recorded in a group are removed, auto cleaning

## Features
- [X] Hide/Show group
- [X] View in UI hidden tabs
- [X] Keep reference on hidden tabs after a browser restart
- [X] Close a hidden tab from the UI
- [X] Close automatically hidden tabs not in a group (in case of leak) 
- [X] Close all hidden tabs in a specific group
- [X] Close all hidden tabs (button in option)
- [X] Option if you want to discard or not the tabs on hiding

## Bugs 
 - [ ] Some website are always reloaded (after being discarded by FF ???), and thus the content (forms...) is lost 

## About memory
- Automatically discarded if option is set
- Discard action is not working on all websites (cf [Add forceDiscard property to tabs.discard](https://bugzilla.mozilla.org/show_bug.cgi?id=1420681))

## Limits
- Pinned tabs can't be hidden
- Tabs that are sharing the screen, microphone or camera cannot be hidden.
- The current active tab cannot be hidden.
- Tabs that are in the process of being closed cannot be hidden.

In all those cases, the tabs are closed completely.

Also, I will have to test deeply all the code. But, it is coming :)
