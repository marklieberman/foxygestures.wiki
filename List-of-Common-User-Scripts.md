This page is a collection of frequently requested user scripts. It can serve as a temporary repository until a more permanent solution for sharing user scripts can be implemented.

Substitute 'commandOpenLinkInNewBackgroundTab' as desired for any user script that opens a link in a foreground tab.

### Go to URL
Substitute your home page for a 'Go Home' command.
```js
executeInBackground(() => {
   getActiveTab(tab => browser.tabs.update(tab.id, { url: 'http://www.reddit.com' }));
});
```

### Open a URL in a New Foreground Tab
```js
data.element.linkHref = 'http://www.reddit.com';
executeInBackground(data => commandOpenLinkInNewForegroundTab(data), [ data ]);
```

### Hybrid: Open Link/New Tab in a New Foreground Tab
```js
if (data.element.linkHref) { 
    executeInBackground(data => commandOpenLinkInNewForegroundTab(data), [ data ]); 
} else { 
    executeInBackground(data => commandNewTab(data), [ data ]); 
}
```

### Hybrid: Search Text/Open Link in a New Foreground Tab
```js
// Note: in this script we replace the linkHref property on the event data so we can re-use the built in open link command.

let selectedText = window.getSelection().toString();
if (selectedText) {
    // Check if the selection looks like a hyperlink.
    if (/\s*https?:\/\//.test(selectedText)) {
        // Open the link in a new foreground tab.
        data.element.linkHref = selectedText.trim();
        executeInBackground(data => commandOpenLinkInNewForegroundTab(data), [ data ]);
    } else {
        // Search for the selected text in a new foreground tab.
        data.element.linkHref = 'https://encrypted.google.com/search?q=' + encodeURIComponent(selectedText);
        executeInBackground(data => commandOpenLinkInNewForegroundTab(data), [ data ]);
    }
} else
if (data.element.linkHref) {
    // Open the link in a new foreground tab.
    executeInBackground(data => commandOpenLinkInNewForegroundTab(data), [ data ]);
}
```