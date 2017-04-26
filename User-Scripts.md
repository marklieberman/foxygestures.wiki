User scripts are subject to all of the usual limitations of web extensions. Specifically, the user script is evaluated in the [content script](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts) environment. Within the content script you will have limited access to web extension APIs.

To access privileged APIs, the user script must execute in the [background script](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#Background_scripts) environment. Foxy Gestures provides a `executeInBackground()` function to allow user scripts to execute code in the background.

Available web extension APIs are restricted based on the permissions key in [manifest.json](https://github.com/marklieberman/foxygestures/blob/master/src/manifest.json) so please create an issue if you require access to additional APIs.

## Examples:

## Reference:


