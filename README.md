# Tab Group Bookmarks

A Chrome extension that saves tab groups as bookmark folders.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/tab-group-bookmarks/nagofdenmijmaimokdgglgbgfokkejho)

<img src="docs/popup-groups.png" width="320" alt="List of tab groups with a Copy URLs button for each group"> <img src="docs/popup-folders.png" width="320" alt="Bookmark folder picker">

## Features

- Lists all tab groups in the current window
- Saves all tabs in a group as bookmarks inside a chosen folder
- Copies the URLs of all tabs in a group to the clipboard, one per line
- Skips duplicate URLs automatically
- Prompts for a name if the group is unnamed

## Usage

1. Click the extension icon in the toolbar
2. Select a tab group to save
3. Choose a destination bookmark folder
4. Click **Save Here**

To copy the URLs of a group, click **Copy URLs** next to its name.

## Permissions

| Permission | Reason |
|------------|--------|
| `tabGroups` | Read tab groups in the current window |
| `tabs` | Read tab URLs and titles |
| `bookmarks` | Create bookmark folders and bookmarks |
