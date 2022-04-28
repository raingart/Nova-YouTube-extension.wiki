This page contains a description of the plugins available in the "Nova YouTube™" extension.

**Attention** information may be outdated and may differ from the current version.

## HEADER SECTION
###### [page-logo]
### YouTube logo
Change to a custom YouTube logo link. For example, change the link to a channel that interests you or [subscriptions page](https://www.youtube.com/feed/subscriptions)

***
###### [header-short]
### Compact header
Makes the header bar short hight.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/header-short.png" width="740">

***
###### [header-unfixed]
### Header unfixed
Header scrolls with the page. Useful for smaller screens.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/header-unfixed.png" width="740">

***
## OTHER SECTION
###### [channel-default-tab]
### The default tab on the channel page
By default, the "Home" tab is uninformative and useless. The specified tab will be active when opening users or channel pages.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/default-channel-tab.png" width="640">

***
###### [redirect-disable]
### Clear links from redirects
Clear external links from redirects.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/redirect-disable.png">

***
###### [search-filter]
### Search Filter
Hides the specified channels on the search page.

Youtube, because of its "[Filter bubble](https://wikipedia.org/wiki/Filter_bubble)", will forever impose on you channels that you were once subscribed to or they "intersect in your interests".

**System Load**: Average

***
###### [disable-page-sleep]
### Disable page sleep
Automatically clicks on "YES" the message "Video paused". To continue playback.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/disable-page-sleep.png" width="400">

***
###### [thumbnails-title-normalize]
### Normalize title
Many channels abuse CAPITAL lettersin the videos title.
There are two ways to normalize.
1. Via CSS a very fast and easy way. _But it is global (Affects all title). And for example, the abbreviations of the "CPU, GPU" will turn into "Cpu, gpu", which is incorrect._
2. Parse through regex (regular expression) To skip titile if it uses more than a few words. _This method creates a high load and can slow down the page. But most importantly, sometimes it leads to the fact that after by Youtube shuffle the results of the issuance, the old titles may remain with other videos._

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-title-normalize.png" width="740">

**System Load**: High

***
###### [thumbnails-clear]
### Clear thumbnails
Replaces the clickbait preview specified by the author for one of the images inside the videos.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-clear.png" width="640">

**Attention** not available for premier and live now.

**System Load**: Average

***
###### [thumbnails-watched]
### Mark watched

**Known bug!**: Only the outline/border works. Other selection methods in Chome\ium do not work!

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-watched.png">

***
###### [thumbnails-mix-hide]
### Hide 'Mix' thumbnails
Hides the playlist of the video that you watched

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-mix-hide.png">

***
###### [scroll-to-top]
### Scroll to top button
Shows the scroll button to the top of the page when lowering it.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/scroll-to-top.png" width="740">

***
###### [page-title-time]
### Show time in tab title
Show the current time of the video on the title. It makes sense if you are listening in the background and do not want to switch to the tab to find out how much time is left.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/page-title-time.png">

***
###### [dark-theme]
### Dark Theme
Makes sense if your youtube cookie settings are automatically erased. Else use the button menu.

**Known bug!**: During the tests, a serious error was discovered. The plugin will reload the page for the changes to take effect. For example, it cycles through page reloads if another plugin or YouTube itself is blocking the desired cookie setting from being changed.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/dark-theme.png">

***
###### [shorts-disable]
### Disable shorts
Hides short videos thumbnails from pages.

***
###### [shorts-redirect]
### Shorts to normal video
Redirects open links to a page with a standard player.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/shorts-redirect.png">

***
###### [premiere-hide]
### Hide Premieres
Hides Premieres videos thumbnails from pages. If you don't care about uncoming videos.

***
## PLAYER SECTION
###### [ad-skip-button]
### Ad Video Skip
Automatically clicks on the "Skip ad" button in the player.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/ad-skip-button.png">

***
###### [player-hotkeys-focused]
### Player hotkeys always active
When pressed on the keyboard, it switches focus from all elements (except text input) to the player itself. Simplifying the use of player hot keys.

**Known bug!**: In the Window OS the operation of hot keys sometimes does not work. This is because of the sharing of focus as a browser tab bar and site container area.

***
###### [pause-background-tab]
### Pauses playing videos in other tabs
Stops playing videos in background tabs when playing in the current tab. Allows you to play only one instance of the video. Works in other browser instances too, Except Incognoio Mode.

***
###### [player-pin-scroll]
### Pin player while scrolling
Fixes the video player in focus while scrolling the page. ([similar plugin](#:~:text=picture-in-picture))

**Known bug!**: Progressbar may not match in docked mode.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-float-scroll.png">

***
###### [video-quality]
### Video quality
When you start the tab sets the quality of the video being played. In iframe works on a different principle than on YouTube pages.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-quality.png">

***
###### [rate-wheel]
### Playback speed control
Change the speed of video playback with the mouse mouse + keyboard key.

**Known bug!**: If "Default speedup" is not a multiple of "Step"(Rate), then the speed change at the moment of initialization, the speed is equal to the minimum (x0.25)

**Known bug!**: Does not work in full screen mode.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/rate-wheel.png">

***
###### [player-indicator]
### Replace default indicator (bezel)
Replaces the default indicator with a custom one.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-indicator.png" width="740">

***
###### [video-autopause]
### Video autopause
Disables autoplay

***
###### [player-buttons-custom]
### Custom buttons
Possibility to select additional buttons in the player.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-buttons-custom.png">

List of available buttons:
* quick-quality - Does not apply to the next videos. Unlike property "Save manually selected for the same tab" in [similar plugin](#video-quality)
* toggle speed - Toggle video speed. If the initial video speed is different from the default. Switch between default rate and initial
* screenshot - Take video screenshot
* picture-in-picture - [similar plugin](#player-pin-scroll)
* pop-up player - Open embed player in a new window.
* rotate - Rotate video.
* thumbnail - See video thumbnail

***
###### [theater-mode]
### Theater Mode
Switches the video player to the width of the screen.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/theater-mode.png">

***
###### [subtitle-transparent]
### Transparent subtitles (captions)
Changes the subtitle background to transparent.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/subtitle-transparent.png">

***
###### [time-jump]
### Time jump
Skip time in seconds when press hotkeys. For example, an advertising insert.

***
###### [volume-wheel]
### Volume control
Allows you to change the volume of the video with the mouse. It works only when the mouse is in the area of ​​the player.

**Known bug!**: Does not work in full screen mode.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/volume-wheel.png" width="740">

***
###### [player-control-autohide]
### Hides the player control panel
Hides the video control panel until you hover over it with the mouse.

***
###### [player-float-progress-bar]
### Float player progress bar
Shows a miniature player progress bar when the player control panel is hidden.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-float-progress-bar.png">

***
###### [time-remaining]
### Remaining Time
Show the remaining time inside the player.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/time-remaining.png">

***
###### [video-screenshot]
### Take video screenshot

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-screenshot.png">

***
###### [player-loop]
### Loop playback
Loop video playback

***
###### [video-unblocker]
### Unblock video
If you see an error 'is not available in your country'. It simply redirects the video to an external [service](hooktube.com). Only works if the video is restricted to more than one country.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-unblocker.png">

***
###### [player-resume-playback]
### Resume playback time state
Stores the last playing time in the tab. On page reload, restoring the last progress time.

**Attention** [YouTube History](https://myactivity.google.com/activitycontrols/youtube) does the same.

***
###### [video-next-autoplay-disable]
### Disable autoplay next video
Makes sense if your youtube cookie settings are automatically erased. Else use the button in the player.

**Known bug!**: During the tests, a serious error was discovered. The plugin will reload the page for the changes to take effect. For example, it cycles through page reloads if another plugin or YouTube itself is blocking the desired cookie setting from being changed.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-next-autoplay-disable.png">

***
## COMMENTS SECTION
###### [comments-visibility]
### Hide comments
Disable/hide the comment block from the video page.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/comments-visibility.png" width="740">

***
###### [comments-expand]
### Expand comments
Auto click to "Read more" on comment. "Expand view reply" - show comments to a comment.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/comments-expand.png" width="740">

***
###### [square-avatars]
### Square avatars
Replaces round avatars with square ones

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/square-avatars.png">

***
###### [comments-popup]
### Comments show in popup
Allows you to quickly look at the comments without losing focus on the video ([similar plugin](#player-pin-scroll)), and without wasting time scrolling

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/comments-popup.png">

***
## DETAILS SECTION
###### [channel-videos-count]
### Show channel videos count
Displays the number of all uploaded videos by the channel.

_**Correct work may require a personal "YouTube API key"**_

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/channel-videos-count.png">

**Known bug!**: Wrong order. First videos count.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/channel-videos-count_wrong_order.png">

**System Load**: Average

***
###### [video-description-expand]
### Expands video description
Opens a full text video description

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-description-expand.png">

***
###### [description-timestamps-scroll]
### Disable timestamps scrolling to player
When you click on links with time markers on the video page, you will no longer scroll to the player. Useful for example when selecting music in playlist.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/description-timestamps-scroll.png">

***
###### [description-popup]
### Description show in popup
Allows you to quickly look at the description. Useful for small screens or long text descriptions.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/description-popup.png">

***
## SIDEBAR SECTION
###### [related-visibility]
### Hide related section
Collapse or removes the related block (vertical video list on the right) from the video page.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/related-visibility.png">

***
###### [livechat-visibility]
### Hide livechat
Collapse or removes the livechat block from the video page.

***
###### [playlist-duration]
### Show Playlist Duration
Summarizes the total time of available videos in the playlist.

<img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/playlist-duration.png">

**Attention** only works with playlists that have an end or are not very large.

***
###### [playlist-reverse]
### Reverse playlist order
Allows you to play the playlist in chronological order.

**Caution!** The plugin is technically incorrect implementation. Previous button does not work. Correct rotation of the playlist structure is not available.

**System Load**: Average