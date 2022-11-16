# Program settings

## Basis
- ```Data path``` - this is the root path where the data will be placed.
- ```Large/Small image size``` - the size of the user icons.
- ```Collections folder``` - just the name of the collections folder.
- ```Maximum download tasks of users``` - the number of simultaneously downloading profiles.
- ```Maximum download tasks of channels``` - the number of simultaneously downloading channels.
- ```Check new version at start```
- ```Imgur Client ID``` - Imgur client ID to Bypass NSFW protection and download galleries
- ```Show groups``` - Show user site groups
- ```Use user grouping``` - Group users by groups and/or labels. If disabled, users will not be grouped by site or label.

![Basis settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsGlobalBasis.png)

## Behavior
- ```Exit confirm``` - ask for confirmation before closing the program
- ```Close to tray``` - close program to system tray
- ```Fast profiles loading``` - fast loading profiles in the main window. **Be careful with this setting. Fast loading leads to the highest CPU usage.**
- ```Delete data to recycle bin``` - delete data to recycle bin or permanent
- ```Open the Info form when the download start```
- ```Open the Progress form when the download start```
- ```Don't open again``` - Do not automatically open the corresponding form if it was once closed
- ```Folder cmd``` - the [command](#folder-command) to open a folder
- ```Close cmd``` - this [command](#scrawler-script-text-examples) will be executed when SCrawler is closed

![Behavior settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsGlobalBehavior.png)

## Notifications
- ```Silent mode``` - Temporarily disabling notifications. This setting is not stored in the settings file. It is valid until you turn it off or close the program.
- ```Show notification``` - This is the base value of notifications. If you disable it, notifications will not appear at all.
- ```Profiles``` - Show notifications when profiles download is complete.
- ```AutoDownloader``` - Show AutoDownloader notifications.
- ```Channels``` - Show notifications when channels download is complete.
- ```Saved posts``` - Show notifications when saved posts download is complete.

![Notifications settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsGlobalNotifications.png)

## Defaults
- ```Separate video folder``` - this means that video files will be placed in a separate folder in the user's folder to store video files separately from images.
- ```Temporary``` - this parameter specifies how users will be created by default in the user creation form.
- ```Download images/videos``` - defaults for creating new users
- ```Download jpg instead of webp``` - save ```webp``` images as ```jpg```

![Default settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsGlobalDefaults.png)

## Downloading
- ```Update user description every time``` - this means that the user description (if implemented) will be checked when the user is parsed. If the current user description does not contain a new description, then a new one will be added via a new line.
- ```Change file names``` - name files by name (not by original names)
  - Options:
    - ```Replace file name by date``` - the file name will be replaced with the date of the file was posted
    - ```Add date/time to file name``` - the date will be appended to the file name
  - Parameters:
    - ```Date``` - append date to file name
    - ```Time``` - append time to file name
    - Date positions ```Start/End``` - date and/or time will be appended to the end or beginning of the file name
- ```Script``` - [script](#how-to-use-the-script) to be executed after the user download is complete. If the checkbox is checked, new users will be created with the ```Use script``` option.
- ```After download cmd``` - this [command](#scrawler-script-text-examples) will be executed after all downloads are completed
- ```Add missing information to log``` - Text will be added to the log stating that the [missing posts](https://github.com/AAndyProgram/SCrawler/wiki/#missing-posts) exist.
- ```Add missing errors to log``` - Each error that prevents SCrawler from downloading a file will be added to the log.
- ```Trying to download missing posts using regular download``` - If missing posts exist, the missing posts will attempt to be downloaded via user download.

![Default settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsGlobalDownloading.png)

## Channels
- ```Channels rows/columns``` - how many rows and columns will be displayed in the channels form. For example: rows = 2; columns = 5. In this case, 10 images will be placed on one page in two rows of 5 columns. **Please don't set too high value.**
- ```Download limit for channel user``` - the amount of media will be downloaded if the user added from the channel.
- ```Copy channel user image``` - the image posted by user in the channel will be copied to the user folder when user will be created.
- ```Create temporary users``` - users will be created marked 'Temporary' when created from channel.

![Channels settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsGlobalChannels.png)

## Feed
- ```Feed rows/columns``` - how many rows and columns will be displayed in the feed form
- ```Endless feed``` - go to the next page when you reach the end
- ```Add the session number to the post title``` - The session number will be displayed to the left of the post title. A session is every time when you (or [AutoDownloader](#automation)) download data.
- ```Add the date to the post title``` - The download date and time will be displayed to the right of the post title.
- ```Store session data``` - If checked, session data will be stored in an xml file.

![Feed settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsGlobalFeed.png)

# Site settings

## Sites requirements

- [Reddit](#reddit-requirements)
- [Twitter](#twitter-requirements)
- [Instagram](#instagram-requirements)
- [RedGifs](#reddit-requirements)
- [TikTok](#tiktok-requirements)
- [PornHub](#pornhub-requirements)
- [XHamster](#xhamster-requirements)
- [XVIDEOS](#xvideos-requirements)
- [LPSG](#lpsg-requirements)

## Site default fields
- ```Path``` - where Reddit users' data will be placed.
- ```Saved posts path``` - if you wish, you can specify a special path for saved posts. Leave it blank to use the default path. Saved Twitter posts are posts that you have bookmarked.
- ```Cookies``` add cookies from your browser (click the pencil button to open the cookies editor).
- ```Download site data``` - You can disable downloading data from the site if you need it. If disabled, this site's data will not be downloaded.
- ```Get user media only``` - the default for creating new users
- ```Temporary```, ```Download images/videos``` - personal site settings by default for creating new users. Means the same as the parameters of the same name on the ```Defaults``` tab. If the checkbox is in an intermediate state, then the same name setting of the ```Defaults``` tab will be used instead. Otherwise, this setting will be applied.

## ffmpeg

To download videos hosted on Reddit you need to download the ffmpeg.exe and place it in the SCrawler folder. It is also required for xvideos downloader. **You can download ffmpeg from the [official repo](https://github.com/GyanD/codexffmpeg/releases/tag/2021-01-12-git-ca21cb1e36) or [from my first release](https://github.com/AAndyProgram/SCrawler/releases/download/1.0.0.0/ffmpeg.zip)**

**ffmpeg only works with the x64 version of the program.**

## Reddit

The Reddit parser can parse data without cookies, but you can add it if you like.

- ```Use M3U8``` - If you are using an x86 program, you will not be able to use the M3U8 download. In other cases, this setting controls how to download videos hosted on Reddit. There are two ways to download: the mp4 file as is, but without an audio track, and through an m3u8 playlist that contains an audio track.
- ```Saved posts user``` - your personal Reddit username to download your saved posts (this feature requires cookies)

![Reddit settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteReddit.png)

### Reddit requirements
- [Cookies](#how-to-set-up-cookies) for downloading saved posts
- [ffmpeg](#ffmpeg) for downloading videos hosted on reddit (only for x64 program)
- [Imgur client ID](#how-to-find-imgur-client-id) to download Imgur content posted on reddit
- [RedGifs credentials](#redgifs-requirements) to download RedGifs content posted on reddit

### Reddit user settings
- ```View``` - works the same as Reddit view modes (```new```, ```hot```, ```top```)
- ```Period``` - only works with ```Top``` view mode and the same as Reddit periods

![Reddit user settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsRedditView.png)

## Twitter
- [```Authorization```](#how-to-find-twitter-tokens) - Bearer token. Must start with ```Bearer ``` word followed by a space.
- [```Token```](#how-to-find-twitter-tokens) - in this field you need to put ```x-csrf-token```.
- ```Saved posts user``` - your personal Reddit username to download your saved posts (bookmarked).

![Twitter settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteTwitter.png)

### Twitter requirements
- [```Cookies```](#how-to-set-up-cookies)
- [```Authorization```](#how-to-find-twitter-tokens)
- [```Token```](#how-to-find-twitter-tokens)
- ```Saved posts user``` for download saved posts (bookmarked)

### How to find Twitter tokens
1. Open Google Chrome, Edge or FireFox.
1. Go to https://twitter.com
1. Press three-dots-button - More tools - Developer tools (or just press ```Ctrl+Shift+I```).
1. Go to the network tab
1. In the window where you have twitter open, click on first post you see (**CLICK ON THE POST DATE**)
1. Then look at the dev tools and in the first lines you will see what you need! In the list on the left, find a query that starts with ```TweetDetail?```... and click on it
1. Scroll down to ```Request Headers``` then find the fields below:
    - ```authorization: Bearer .......``` - this is the authorization token. You need to copy the text from starting with the word ```Bearer``` to the end of the line and paste it into the ```Authorization``` field on the Twitter settings form.
    - ```x-csrf-token: ...............``` - this is csrf token. You need to copy all the text after the words ```x-csrf-token:``` and paste it into the ```Token``` field on the Twitter settings form


## Instagram
- Authorization
  - ```Hash``` - in this field you need to put the hash of the Instagram session ([how to find](#how-to-find-instagram-hash)).
  - ```Hash 2``` - in this field you need to put the [hash of the Instagram session for saved posts](#how-to-find-instagram-hash).
  - ```x-csrftoken``` - [how to find](#how-to-find-instagram-authorization-headers)
  - ```x-ig-app-id```, ```ix-ig-www-claim``` - [how to find](#how-to-find-instagram-authorization-headers)
  - ```Saved posts user``` - your personal Instagram username to download your saved posts
- Other parameters
  - ```Request timer``` - this is the time value (in milliseconds) the program will wait before processing the next ```Request time counter``` request (**it is highly recommended not to change this default value**)
  - ```Request time counter``` - how many requests will be sent to Instagram before the program waits ```Request timer``` milliseconds (**it is highly recommended not to change this default value**)
  - ```Post limit timer``` - this is the time value (in milliseconds) the program will wait before processing the next request after 195 requests (**it is highly recommended not to change this default value**)
- ```Get stories```
- ```Get tagged photos```
- ```Tagged notify limit``` - Limit of new tagged posts when you receive a notification (read more [here](#instagram-tagged-posts-limit))

![Instagram settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteInstagram.png)

- Other settings
  - Download Timeline
  - Download Stories and Tagged data
  - Download saved posts

**ATTENTION!**

**These settings are not for configuration! Sometimes SCrawler determines some of the error codes as expired credentials. In order to protect your Instagram account from being banned, SCrawler temporarily disables the download module where an error occurred. In this case, a notification will be added to the log. If you have verified your credentials and there are no changes, you can simply re-enable the module manually.**

**When you change credentials, SCrawler changes these values depending on the required fields.**

![Instagram additional settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteInstagramAdditional.png)

### Instagram requirements

**[COOKIES](#how-to-set-up-cookies) ARE REQUIRED ANYWAY**

- To download timeline, stories and tagged posts
  - [```Cookies```](#how-to-set-up-cookies)
  - [```Hash```](#how-to-find-instagram-hash)
  - [```x-csrftoken```](#how-to-find-instagram-authorization-headers)
  - [```x-ig-app-id```](#how-to-find-instagram-authorization-headers)
  - [```ix-ig-www-claim```](#how-to-find-instagram-authorization-headers)
- To download saved posts
  - [```Cookies```](#how-to-set-up-cookies)
  - [```Hash 2```](#how-to-find-instagram-hash)
  - [```x-csrftoken```](#how-to-find-instagram-authorization-headers)
  - [```x-ig-app-id```](#how-to-find-instagram-authorization-headers)
  - [```ix-ig-www-claim```](#how-to-find-instagram-authorization-headers)
  - ```Saved posts user```

*Both Hash and Hash2 are user hashes. I have never seen them change.*

### How to find Instagram Hash
1. Open browser developer tools
1. Go to ```Network```
1. If this tab contain any data, clear it.
1. Open any profile for ```Hash``` or your saved Instagram posts for ```Hash 2```.
1. Click ```Ctrl+F``` and find the text ```query_hash=```. The  alphanumeric value after the equal sign is the required hash.
    - You can find two different hashes. The first is good, the second is wrong.
      - https://www.instagram.com/graphql/query/?query_hash=abcde12345abcde12345abcde12345ab&variables={"id":"123456789","first":12}
      - https://www.instagram.com/graphql/query/?query_hash=54321edcba54321edcba54321edcba54&variables={"user_id":"123456789","include_chaining":true,"include_reel":false,"include_suggested_users":false,"include_logged_out_extras":false,"include_highlight_reels":true,"include_live_status":true}
1. Copy this and paste it into the  corresponding (```Hash```, ```Hash 2```) field on the Instagram settings form.

**If you don't see the required hash:**

**Refresh the page several times or go to the main page and return to the profile until you see the hash you need.**

**NEVER use wrong credentials! I specially wrote there that there are two different credentials. Using the wrong credentials may result in your account being banned!**

### How to find Instagram authorization headers
1. Open browser developer tools
1. Go to ```Network```
1. If this tab contain any data, clear it.
1. Open profile tagged photos.
1. Click ```Ctrl+F``` and find the text ```x-ig-app-id``` and ```x-ig-www-claim```.
1. Copy the values and paste them into the corresponding fields on the Instagram settings form.

### Instagram limits

Instagram API is requests limited. For one request, the program receive only 50 posts. Before catching error 429, the program can process 200 requests. I reduced this to 195 requests and set a timer to wait for the next request after. This was added to bypass error 429 and prevent account ban.

### Instagram tagged posts limit

When the number of tagged posts exceeds the tagged posts limit, you will be asked what to do about it. This message box protects you from account ban and long wait times.

**ATTENTION. Change the default parameters at your own risk. If you do this, I don't guarantee that your account will not be banned.**

- ```Continue``` - Continue downloading
- ```Continue unnotified``` - Continue downloading and cancel further notifications in the current downloading session
- ```Limit``` - Enter the limit of posts you want to download
  - ```Confirm``` - Confirm the number you entered
  - ```Try again``` - You will be asked again about the limit
  - ```Other options``` - The main message with options will be displayed again
  - ```Cancel``` - Cancel tagged posts download operation
- ```Disable and cancel``` - Disable downloading tagged data and cancel downloading tagged data
- ```Cancel``` - Cancel tagged posts download operation

## RedGifs
- ```Token``` - "Bearer" token ([how to find](#how-to-find-redgifs-token))

![RedGifs settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteRedGifs.png)

### RedGifs requirements
- [```Token```](#how-to-find-redgifs-token) - click on the curved arrows to refresh the token. Updated automatically. *You don't need to set it manually.*

### How to find RedGifs token
1. Open browser developer tools
1. Go to ```Network```
1. If this tab contain any data, clear it.
1. Open any RedGifs profile.
1. Click ```Ctrl+F``` and find the text ```Bearer```.
1. Copy the value and paste it into the ```Token``` field on the RedGifs settings form.

## TikTok

![TikTok settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteTikTok.png)

### TikTok requirements
- [```Cookies```](#how-to-set-up-cookies)
  
### TikTok limits

Unfortunately, I didn't understand how to use the 'Cursor' option to get the JSON response. In this case, I can only parse an HTML page that only provides the latest 30 videos. **If you know how to use the cursor option to get a JSON response, you can post with your suggestion [here](https://github.com/AAndyProgram/SCrawler/issues/75).**

## PornHub
- ```Download GIF``` - default for new users.
- ```Download GIFs as mp4``` - download gifs in 'mp4' format instead of native 'webm'.
- ```Photo ModelHub only``` - download photo only from ModelHub. Prornstar photos hosted on PornHub itself will not be downloaded. **Attention! Downloading photos hosted on PornHub is a very heavy job.**
- ```Saved posts user``` - personal profile username (to download saved posts)

![PornHub settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSitePornHub.png)

### PornHub requirements
- [ffmpeg](#ffmpeg) is required anyway (only for x64 program)
- [```Cookies```](#how-to-set-up-cookies) for downloading private videos and saved posts
- ```Saved posts user``` for downloading saved posts

### PornHub additional information

About videos. PornHub has at last three page views (as I've seen). If you find that videos from the account you want to download aren't downloading, you can create a new issue with that account address.

About photos. Photo download problems have the lowest priority. You can still create an issue including the account address where photos are not downloading, but I can't tell you when I will have time to fix it.

## XHamster
- ```Download UHD``` - Download UHD (4K) content

![XHamster settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteXHamster.png)

### XHamster requirements
- [ffmpeg](#ffmpeg) is required anyway (only for x64 program)
- [```Cookies```](#how-to-set-up-cookies) for downloading saved posts

## XVIDEOS
- ```Download UHD``` - Download UHD (4K) content.
- ```Playlist of saved videos``` - Your personal videos playlist to download as 'saved posts'. This playlist must be private (Visibility = ```Only me```). It also required cookies. This playlist must be entered by pattern: ```https://www.xvideos.com/favorite/01234567/playlistname```.

![XVIDEOS settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteXvideos.png)

### XVIDEOS requirements
- [ffmpeg](#ffmpeg) is required anyway (only for x64 program)
- [```Cookies```](#how-to-set-up-cookies) for downloading private videos and saved posts
- ```Playlist of saved videos``` for downloading saved posts

## LPSG

![LPSG settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsSiteLPSG.png)

### LPSG requirements
- [```Cookies```](#how-to-set-up-cookies)

# Download groups

In many cases, you may need to download some users. You can group these users and make it easier to download them without having to select them every time.

It is very easy to create a new group. Just click the ```Add a new download group``` button (main window - ```Download all``` menu) to create a new one.

- ```Name``` - group name
- ```Temporary``` - users marked as temporary (indeterminate state to not use this option) will be downloaded
- ```Favorite``` - users marked as favorite (indeterminate state to not use this option) will be downloaded
- ```Ready for download``` - users marked as ```Ready for download``` will be downloaded
- ```Ignore ready for download``` - this option tells the program to ignore the ```Ready for download``` user option and download the user anyway
- ```Labels``` - You can select labels.
  - ```Pencil``` button for selected labels. Only users who have one or more of these labels will be downloaded.
  - ```Red X``` button for excluded labels. Users who have one or more of these labels will be excluded from the download.
- ```Sites``` - You can select sites.
  - ```Pencil``` button for selected sites. Only users from the sites you have selected will be downloaded.
  - ```Red X``` button for excluded sites. Users from the sites you have selected will be excluded from the download.

You can set both selected and excluded options for each selection.

**Only those users who match all of these parameters (logical operator ```AND```) will be downloaded.**

![Group creator](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/GroupCreating.png)

For each group, SCrawler creates a new menu, which is placed in the ```Download all``` menu of the main window. If a group has a number on the left (1-9), that group can be downloaded using ```Ctrl```+```Number```. Each group also has several options:
- ```Edit``` - edit group
- ```Delete``` - delete group
- ```Download``` - download with the options you have set
- ```Download FULL``` - Download with the options you have set. ```Ready for download``` option will be ignored.

![Groups context](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/MainWindowGroups.png)

# Automation

You can set up automatic downloads. You can find these settings in ```Settings-Automation``` or by clicking the ```Automation``` button in the ```Download all``` drop-down list in the main window.

![Groups context](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/MainWindowGroups.png)

**Scheduler**:
- ```Add```, ```Edit```, ```Delete``` - operations with the selected plan;
- ```Update``` - refresh list;
- ```Start``` - run the created (stopped) plan;
- ```Skip``` - skip next run.

![Scheduler](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsScheduler.png)

**Plan**:
- ```Disable``` - Disable automatic downloads.
- ```All``` - Download all existing user profiles (```Ready for download``` is not respected).
- ```Default``` - Download all existing user profiles marked ```Ready for download``` (equivalent  to ```Download all```).
- ```Specified``` - Specify custom download options (read more [here](#download-groups)).
- ```Groups``` - Automatic downloading of one or more existing groups (read more [here](#download-groups)).
- ```Show notifications``` - Show notification when there is new downloaded data.
- ```Simple``` - Show a simple notification instead of a user notification. This means that if any user data has been downloaded with the plan, a simple notification will be shown with the number of users downloaded. The 'Image' and 'User icon' parameters will be ignored.
- ```Image``` - Show downloaded image in notification.
- ```User icon``` - Show user icon in notification.
- ```Timer``` - Download timer (in minutes).
- ```Delay``` - Plan launch delay when SCrawler starts.

For ```All```, ```Default```, and ```Specified``` modes, labels and sites can be configured to exclude them.

![Automation settings](https://github.com/AAndyProgram/SCrawler/blob/main/ProgramScreenshots/SettingsAutoDownloader.png)

# Folder command

You can specify a command to open a folder in a special program. Pattern: ```Command "{0}"```. ```"{0}"``` is the path argument. I like to use total commander and I want to open folders in this program. Example: ```D:\TotalCMD\TOTALCMD64.EXE /o "{0}"```.

```"{0}"``` - required argument!

This command can be a batch command or any script file (bat, ps1 or whatever you want) with the incoming argument as a folder path.

# How to set up cookies
1. Open Google Chrome, Microsoft Edge or FireFox.
1. Press three-dots-button - More tools - Developer tools (or just press ```Ctrl``` + ```Shift``` + ```I```).
1. In the opened window, go to ```Application``` - ```Storage``` - ```Cookies```.
1. Copy all text **with mouse**.
1. If you see a cookie value in curly braces (**\{, \}**), you need to remove that line.
1. Open the settings of the site you want to configure (for example, ```Main window``` - ```Settings``` - ```Instagram```).
1. Find the ```Cookies``` field.
1. Click on the ```Pencil``` button.
1. In the cookies editor that opens, click the ```From Google Chrome``` button.
1. Paste the copied cookies text into the opened window and click the ```OK``` button.
1. Close the cookies editor.

**Lines containing a cookie value in curly braces should simply be removed (for example, `{"i_p":0000000000000,"i_l":1}`).**

# How to find Imgur client ID
1. Open browser developer tools
1. Go to ```Network```
1. Go to https://imgur.com/
1. In the list on the left, find a query that contains ```client_id``` and click on it
1. Copy the client id from the ```Request URL```
1. Open settings
1. Paste the copied value into the ```Imgur Clien ID``` field

# How to use the script

You can use a script that will be executed when the user download is complete. When the user download is complete, your script will be executed on the command line with user's path argument (without the trailing slash).

In the settings form, the checkbox indicates how new users will be created: with or without a script mode. If the user is created with script mode, the script will be executed after the download is complete. In the textbox you can set the default script.

In the user creation form, the checkbox specifies whether the script will run or not after the user has finished downloading. You can specify a custom script for this user account in the textbox. If the textbox is empty, the script specified in the settings form will be used.

**The script is only executed when any data has been downloaded. If the data is not downloaded, the script will not be executed.**

## Script examples

Batch:
```Batch
powershell D:\MyPrograms\SocialCrawler\Script.ps1 %1
```
PowerShell:
```PowerShell
$p="$args"
#$p=$args[0], if you use SCrawler PowerShell command
#This is an example of a string sent from SCrawler
#"D:\MyPrograms\SocialCrawler\Data\Reddit\UserName"
#User path is sent without trailing slash!
#Don't forget to quote this argument if it contains spaces.
New-Item -Path "$p\TestDir" -ItemType Directory
```

## SCrawler script text examples

SCrawler Batch command:
```
D:\MyPrograms\SocialCrawler\Script.bat "{0}"
```
SCrawler Batch command 2:
```
D:\MyPrograms\SocialCrawler\Script.bat
```
SCrawler PowerShell command:
```
powershell D:\MyPrograms\SocialCrawler\Script.ps1 "{0}"
```
SCrawler PowerShell command 2:
```
powershell D:\MyPrograms\SocialCrawler\Script.ps1
```