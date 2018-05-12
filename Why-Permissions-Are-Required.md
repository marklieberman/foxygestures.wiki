Foxy Gestures requires a lot of permissions because it supports a wide variety of commands. The pages provides a rationale for each requested permission.

__Access your data for all websites__

Foxy Gestures injects some JavaScript into every webpage you visit to capture mouse events. This is required to support mouse gestures. As a consequence of this, Foxy Gestures can theoretically read any cookies, local storage, or form inputs on the page. This is the [<all_urls> pattern](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/match_patterns) for content_scripts in manifest.json.

__Read and modify browser settings__

Required to modify contextmenu event for OSX/Linux support and to read the homepage URL for Go Home command. This is the [browserSettings](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/browserSettings) permission in manifest.json.

__Access browser tabs__

This is required to support New Tab, Open in New Tab, etc. commands and for User Scripts. This is the [tabs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/tabs) permission in manifest.json.

__Access recently closed tabs__

This is required to support Undo Close command and for User Scripts. This is the [sessions](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/sessions) permissions in manifest.json. 

### Optional Permissions

Beginning with version 1.1.1 and Firefox 60, the following permissions are optional. They will only be requested if you assign a command that requires the permission. These permissions can be managed in the More Preferences tab.


__Download files and read and modify the browsers download history__

Required for Save As/Save Now commands and for User Scripts. This is the [downloads](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/downloads) permission in manifest.json.

__Input data to the clipboard__

Required for Copy URL (coming soon, see [#97](https://github.com/marklieberman/foxygestures/issues/97)) command and User Scripts. This is the [clipboardWrite](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Interact_with_the_clipboard) permission in manifest.json.

__Read and modify bookmarks__

Required for Bookmark URL command. This is the [bookmarks](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/bookmarks) permission in manifest.json.