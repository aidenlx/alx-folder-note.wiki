## Preference for Note File Location

[Check here](https://github.com/aidenlx/alx-folder-note/wiki/folder-note-pref) for more details

## Template

You can specify template to [generate new folder note](https://github.com/aidenlx/alx-folder-note/wiki/create-folder-note#create-new-folder-note-in-file-explorer).

Currently, only `{{FOLDER_NAME}}` and `{{FOLDER_PATH}}` placeholders are supported. 

[Folder Overview](https://github.com/aidenlx/alx-folder-note/wiki/folder-overview) is inserted to new folder note by default. You can remove it from the template by deleting `folderv` code block or specify [default options for folder overview](https://github.com/aidenlx/alx-folder-note/wiki/folderv-options). 

## Auto Rename

With this option enabled, folder and linked note are kept in sync. 

- Folder Note will rename/move with the linked folder when renaming/moving folder
- Rename folder note will rename the linked folder as well
  - only work with [`same name` staragies](https://github.com/aidenlx/alx-folder-note/wiki/folder-note-pref)
  - ❗️folder note will lose link if being renamed under [`index file` staragy](https://github.com/aidenlx/alx-folder-note/wiki/folder-note-pref)

## Hide Note in Explorer

With this option enabled, folder note is hidden from file explorer and can be accessed from folder. 

What's more, you can reveal(highlight) linked folder in file explorer from the opened folder note via `reveal file in file exploer` option in `more options` menu

![reveal folder in file exploer](https://user-images.githubusercontent.com/31102694/128694966-6517df3b-8994-408d-bf6c-49a5ea16b7be.gif)