### v1.0
* [x] On new command create, then assign hotkey, then enable hotkey, then share. I need to do exe removeHotkey addHotkeyo therwise it gets filename unknown
* [x] Update app page on focus
  * [x] Edit page should show "removed hotkey" if come back to it after it was removed
* [x] Share dialog with comment, and progress updates
  * [ ] Maybe fix it so i can share multiple at once *(for now, v1.0 I am having the modal blocking till its done)*
* [ ] On modifier up, if it happens after upping from the hotkey, it seems to be allowed through, make sure the modifier ups are not allowed until all keys are released
* [x] Maybe don't show the oauth section until after approved.
* [ ] Command functions
  * [x] Prepare tab for Comm
  * [ ] Maybe find online API for babeling code if code includes `/*babel*/` in it
    * [ ] If I do parent then maybe prepare tab for babel-polyfill

### v1.1
* [ ] Mac and Linux exe

### v1.2
* [ ] Update on hotkey commands on homepage
* [ ] Version looking on community page
* [ ] Maybe filter by "Installed" on community page
* [ ] Finish localization
* [ ] Try to find a community to localize webext json files
* [ ] Any time `callIn('Exe', 'addHotkey'` fails then I should disable the hotkey IF it is enabled
