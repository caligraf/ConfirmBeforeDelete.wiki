Welcome to the ConfirmBeforeDelete wiki!

ConfirmBeforeDelete  is an extension for Thunderbird that shows a confirmation popup window when deleting an items.
Use cases covered are :
- delete directly the mail with shift+del (this function is native on TB)
- delete the contacts in the addressbook and in the contacts panel
- delete mails and folders from the trash
- delete calendar items (if you've Lightning installed)
- empty the trash
- move messages in the trash
- delete messages from search window
- delete message with a choosen tag

Moreover it can block deletion of messages and folder.
All the confirms are active by default, but can be disabled from Add-on Options in Tools menu.
The confirmation for delete mails with Shift+Delete is bound to native TB function, when the option "Enable the confirm to delete the messages with shift+del" is checked it re-enable the TB default confirmation prompt on Shift+Delete.
Localized in english, italian, french, and (thanks to Mark Gerber) german.

For Thunderbird 78 version 1.5.1 is available on [addons.thunderbird.net](https://addons.thunderbird.net/fr/thunderbird/addon/confirmbeforedelete/)

For Thunderbird 68 version 1.3 is available on [addons.thunderbird.net](https://addons.thunderbird.net/fr/thunderbird/addon/confirmbeforedelete/versions/)

For Thunderbird 60 version 0.3.8 is available on [addons.thunderbird.net](https://addons.thunderbird.net/fr/thunderbird/addon/confirmbeforedelete/versions/)


Version 1.3 contains:
Fix of below bugs : 
- open a message in a new window and click on delete button or press del does not show confirmation window
- delete a message in search window does not show a confirmation window

New Feature : 
- possibility to protect message with a particular tag

you can install the version 1.3 if you want to test it [https://github.com/caligraf/ConfirmBeforeDelete/releases/download/1.3/ConfirmBeforeDelete.xpi](https://github.com/caligraf/ConfirmBeforeDelete/releases/download/1.3/ConfirmBeforeDelete.xpi)

Version 1.4
First version compatible with TB 78

Version 1.5.1
Fix bugs related to Address book confirmation deletion

Version 1.5.2
* add option "confirm move folder to trash"
* fix bug when popup was missing when drag and drop folder or message in trash
* for folders always keep TB popup that shows a message when delete a folder in trash

Version 1.5.3
* fix bug when delete a folder from trash
if you find a bug you can open an issue: [issues](https://github.com/caligraf/ConfirmBeforeDelete/issues)