## About memory
- Automatically discarded if option is set
- Discard action is not working on all websites (cf [Add forceDiscard property to tabs.discard](https://bugzilla.mozilla.org/show_bug.cgi?id=1420681))

## Limits
- Pinned tabs can't be hidden
- Tabs that are sharing the screen, microphone or camera cannot be hidden.
- The current active tab cannot be hidden.
- Tabs that are in the process of being closed cannot be hidden.

In all those cases, the tabs are closed completely.

## How to Activate
Not necessary since Firefox 61.

It is only supported in Firefox and is disabled by default. To enable it, visit `about:config` and set `extensions.webextensions.tabhide.enabled` to true
