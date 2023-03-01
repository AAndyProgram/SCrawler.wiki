# Creating user

In the main window, click the ```Add``` button to open the user creation form.

![Add user](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/CreateUserClear.png)
- ```User name``` - you can specify only a username or a link by pattern:
  - Twitter:
    - https://twitter.com/SomeUserName
  - Reddit:
    - https://reddit.com/user/SomeUserName
	- https://reddit.com/u/SomeUserName
    - https://reddit.com/r/SomeSubredditName
  - Instagram
    - https://www.instagram.com/SomeUserName
  - RedGifs
    - https://www.redgifs.com/users/SomeUserName
  - XVIDEOS
    - https://www.xvideos.com/Account-Type/SomeUserName
    - Account-Type/SomeUserName
  - PornHub
    - https://www.pornhub.com/users/UserName
  - XHamster
    - https://xhamster.com/users/UserName
  - Path
    - `D:\Data\`
- ```Friendly name``` - if configured, this name will be displayed in the user list instead of the username (if this field is green, it means that the user site name is shown). `F` button to set the friendly name you configured; `S` button to set site name.
- ```Special path``` - specify a path other than the default path for user data.
- ```Sites combo box``` - site pointers.
- ```Channel``` - profile is subreddit.
- ```Options``` - additional user options
- ```Temporary``` - mark user as ```Temporary```.
- ```Favorite``` - mark user as ```Favorite```.
- ```Download images/videos``` - for the created user, only the selected media types will be downloaded.
- ```Ready for download``` - download this user in the operation ```Download all```.
- ```Get user media only``` - this is an option for twitter only. Download all posts posted by this author.
- ```Add by list``` - add users' profiles by list (new line as separator (```Shift+Enter``` to insert new line)).
  - If you add users by the URL, you must check the ```Auto detect site``` checkbox;
  - If you are adding users by username, you must select the site in the combo box.
- ```Auto detect site``` - add users by the URLs.
- ```Description``` - some information you want to keep. If the ```Add by list``` checkbox is checked, you must enter a list of users in this textbox (```Shift+Enter``` to insert new line);
- ```Labels``` - labels associated with this user (used to filter users in the main window).
- ```Script``` - If the checkbox is checked, script to be executed after the user download is complete. If the text is empty, the script from the global settings will be executed. [How to use the script](https://github.com/AAndyProgram/SCrawler/wiki/Settings#how-to-use-the-script).
If neither ```Temporary``` nor ```Favorite``` is checked, the user will be displayed in the regular site group.

**In collection editing mode checkboxes have three states. When loaded, an indeterminate state means that profiles have different values for this option. When you save, checkboxes that are in indeterminate state will not be applied.**

# Labels

In this form, you can create labels and select them for users.

Click the ```+``` button to add a new one.

You can pick up one or more labels in this form.

![Labels Form](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/Labels.png)

# Hot keys

- ```F2``` - open advanced options
- ```F4``` - open labels form for pick up a label