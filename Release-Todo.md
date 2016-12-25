### v1.0
* [x] On new command create, then assign hotkey, then enable hotkey, then share. I need to do exe removeHotkey addHotkeyo therwise it gets filename unknown
* [x] Update app page on focus
  * [x] Edit page should show "removed hotkey" if come back to it after it was removed
* [x] Share dialog with comment, and progress updates
  * [ ] Maybe fix it so i can share multiple at once *(for now, v1.0 I am having the modal blocking till its done)*
* [ ] On modifier up, if it happens after upping from the hotkey, it seems to be allowed through, make sure the modifier ups are not allowed until all keys are released
* [x] Maybe don't show the oauth section until after approved.
* [ ] Command functions
  * [ ] Prepare tab for babel-polyfill
  * [x] Prepare tab for Comm
  * [ ] Make it support babel at least for the code that eval's in the background.js scope