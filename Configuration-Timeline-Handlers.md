There are handlers within the GHOSTS clients to facilitate a wide-array of user activities. 

There are many sample timelines available in the [master repo - under the Client](https://github.com/cmu-sei/GHOSTS/tree/master/src/Ghosts.Client/Sample%20Timelines).

### Windows

#### 1. BrowserChrome

Controls Google's Chrome browser. Standard configuration is typically browsing an array of urls.

Chrome supports the following TimeLineEvents.Commands:

* **random**: Browses randomly from the list of urls you must supply in the CommandArgs.
* **browse**: Browses to one url only. Typically used for one time events.
* **download**: Once you have browsed to a page, use this to find and click on a link by it's xpath (supplied as CommandArgs[0]).
* **type**: Once you have browsed to a page, use this to type (supplied as CommandArgs[1]). into a text element by its name (supplied as CommandArgs[0]).
* **click**: Once you have browsed to a page, use this to click a link by it's name (supplied as CommandArgs[0]).

#### 2. BrowserFirefox

Controls Mozilla Firefox similar to above. 

#### 3. BrowserIE

Controls Microsoft IE in similar manner as above, excepting that IE only supports browse and random.

#### 4. Clicks

Some security products monitor workstation activity to determine whether someone is using a workstation. This handler inserts random clicks to match monitor expectations.

#### 5. Command

For running windows cmd or PowerShell commands.

#### 6. Excel 

Automates and controls Microsoft Excel.

#### 7. Notepad

Basic task for writing text to Windows Notepad.

#### 8. Outlook

Automates and controls Microsoft Outlook for intra and internet email.

#### 9. PowerPoint 

Automates and controls Microsoft PowerPoint.

#### 10. Reboot

For automating the rebooting of a workstation.

#### 11. Watcher

Watches a file and reports back any touch, modification, etc. of that file.

#### 12. Word

Automates and controls Microsoft Word.

### Linux (beta)

#### 1. Bash
#### 2. Curl (shortcut)