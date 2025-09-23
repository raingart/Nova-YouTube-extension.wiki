This page contains a description of the plugins available in the "Nova YouTube™".

**Attention** information may be outdated and may differ from the current version!

Note:
- **System Load** - indicates how much the plugin will use hardware resources.
- **Integration with YT-API** - points to how the plugin is integrated with the internal code of YouTube. Displays "fragile", and depends on the current YouTube code revision.

#### plugins that should theoretically be compatible with m.youtube:
* [square-avatars](#square-avatars)
* [metadata-hide](#metadata-hide)
* [redirect-disable](#redirect-disable)
* [search-query](#search-query)
* [subscriptions-home](#subscriptions-home)
* [channel-default-tab](#channel-default-tab)
* [shorts-redirect](#shorts-redirect)
* [thumbnails-clear](#thumbnails-clear)
* [thumbnails-title-normalize](#thumbnails-title-normalize)
* [video-autostop](#video-autostop)
* [pause-background-tab](#background-tab)
* [embed-show-control-force](#embed-show-control-force)
* [player-loop](#player-loop)
* [video-quality](#video-quality)
* [player-resize-ratio](#player-resize-ratio)
* [player-resume-playback](#player-resume-playback)
* [save-channel-state](#save-channel-state)
* [video-rate](#video-rate)
* [sponsor-block](#sponsor-block)
* [page-title-time](#title-time)


## OTHER SECTION
###### [disable-video-cards]
### Hide End-Screen info cards
Does the same as disabled "Show in-video info cards" in https://www.youtube.com/account_playback,

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/disable-video-cards.png" width="740">
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/disable-video-cards2.png" width="740">
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/disable-video-cards3.png" width="740">
</details>

**Attention** The plugin has incorporated functionality to hide other useless elements.

***
###### [miniplayer-disable]
### Disable miniplayer
Disables automatic movement of the player when moving to another page

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/miniplayer-disable.png" width="640">
</details>

**Integration with YT-API**: High

***
###### [channel-default-tab]
### The default tab on the channel page
By default, the "Home" tab is uninformative and useless. The specified tab will be active when opening users or channel pages.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/default-channel-tab.png" width="640">
</details>

***
###### [channel-trailer-stop-preload]
### Stop channel trailer
Stops downloading and playing tleyers. Better just block them with an ad blocker. Who is watching them?

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/channel-trailer-stop-preload.png" width="640">
</details>

***
###### [search-filter]
### Blocked channels
Hides the specified channels on the search page.

Youtube, because of its "[Filter bubble](https://wikipedia.org/wiki/Filter_bubble)", will forever impose on you channels that you were once subscribed to or they "intersect in your interests".

**System Load**: Average

**Integration with YT-API**: Average (for mobile)

***
###### [disable-player-sleep-mode]
### Disable page sleep
Automatically clicks on "YES" the message "Video paused". To continue playback.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/disable-player-sleep-mode.png" width="400">
</details>

***
###### [thumbs-title-filter]
### Block thumbnails by title
For example, blocking thumbnails with the word "Unpacking".

**Integration with YT-API**: High

***
###### [thumbnails-title-normalize]
### Normalize title
Many channels abuse CAPITAL lettersin the videos title.
There are two ways to normalize.
1. Via CSS a very fast and easy way. _But it is global (Affects all title). And for example, the abbreviations of the "CPU, GPU" will turn into "Cpu, gpu", which is incorrect._
2. Parse through regex (regular expression) To skip titile if it uses more than a few words. _This method creates a high load and can slow down the page. But most importantly, sometimes it leads to the fact that after by YouTube shuffle the results of the issuance, the old titles may remain with other videos._

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-title-normalize.png" width="740">
</details>

**System Load**: High

**Integration with YT-API**: Average

***
###### [thumbnails-clear]
### Clear thumbnails
Replaces the clickbait preview specified by the author for one of the images inside the videos.

<details>
  <summary>Example image</summary>

  Before:

  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-clear.png" width="">

  After:

  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-clear2.png" width="">
</details>

**Attention** not available for premier and live now.

**System Load**: Average

**Integration with YT-API**: Average

***
###### [thumbs-hide]
### Thumbnails filtering
Blocking thumbnails by type:
- Hide Shorts (min sec)
- Hide Premieres
- Hide Live Streams (Also streamed)
- Hide 'Mix' thumbnails (recommendation with playlist from already watched)

Example images:
<details>
  <summary>Mix:</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-mix-hide.png">
</details>

<details>
  <summary>Premieres:</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/premiere-disable.png">
</details>

<details>
  <summary>Stream:</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/stream-disable.png">
</details>

**Integration with YT-API**: High

***
###### [thumbnails-watched]
### Mark watched

**Known bug!**: Only the outline/border works. Other selection methods in Chome\ium do not work!

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/thumbnails-watched.png">
</details>

***
###### [channel-play-all]
### Add "Play All" button
Adds a link to all uploaded videos of the channel. Duplicate `Play All` links on the `/featured` page.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/channel-play-all.png" width="740">
</details>

***
###### [scroll-to-top]
### Scroll to top button
Shows the scroll button to the top of the page when lowering it.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/scroll-to-top.png" width="740">
</details>

***
###### [shorts-redirect]
### Shorts to normal video
Redirects open links to a page with a standard player.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/shorts-redirect.png">
</details>

**Integration with YT-API**: Average

***
###### [rss-link]
### Add RSS feed link
Add RSS Feed link to channel and playlist.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/rss-link.png">
</details>

***
###### [scrollbar-hide]
### Hide scrollbar in watch page
Hide scrollbar (in watch page).
And optional allow hide in live-chat.


***
## PLAYER SECTION
###### [ad-skip-button]
### Ad intro skip
Automatically clicks on the "Skip ad" button in the player.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/ad-skip-button.png">
</details>

***
###### [player-hotkeys-focused]
### Player hotkeys always active
When pressed on the keyboard, it switches focus from all elements (except text input) to the player itself. Simplifying the use of player hot keys.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-hotkeys-focused.png">
</details>

**Known bug!**: In the Window OS the operation of hot keys sometimes does not work. This is because of the sharing of focus as a browser tab bar and site container area.

***
###### [pause-background-tab]
### Pauses playing videos in other tabs
Stops video playback in background tabs while playing in the active tab. 
This way, only one instance of the video is played. 

Works in other browser instances, except for Incognito mode and some embeds.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/pause-background-tab.png">
</details>

***
###### [player-pin-scroll]
### Pin player while scrolling
Fixes the video player in focus while scrolling the page.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-pin-scroll.png">
</details>

***
###### [video-quality]
### Video quality
Reassigns video quality during playback.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-quality.png">
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-quality2.png">
</details>

- `Use Premium bitrate` - available only to those who subscribe to "Youtube premium". Due to the lack of an available API for selection, an unreliable macro is used to emulate mouse clicks.
- `Save manually selected` - add detector that, when changing the video quality, checks if the focus is on the player settings button and transfers the new one to the `default` variable. Only the current session of the tab is distributed.
- `For Music (in playlists)` - is no point in high quality video for listening to a music playlist in the background.
- `On Full-screen` - allows you to set higher quality for full-screen playback or lower quality if you have "specific tastes"

***
###### [rate-wheel]
### Playback speed control
Change the speed of video playback with the mouse mouse + keyboard key.

**Known bug!**: If "Default speedup" is not a multiple of "Step"(Rate), then the speed change at the moment of initialization, the speed is equal to the minimum (x0.25)

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/rate-wheel.png">
</details>

***
###### [player-indicator]
### Replace default indicator (bezel)
Replaces the default indicator with a custom one.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-indicator.png" width="740">
</details>

***
###### [video-autopause]
### Video autopause
Disables autoplay. There is little that compares to the chirping of cicadas, he singing of birds and the screams of crazy bloggers who have not yet discovered the volume normalization function!

- `Apply to video type` - allows you to limit the application only to the "embed" player
- `Apply if URL references a comment` - why buffering a video if the link leads to a specific comment?

***
###### [video-autostop]
### Stop video preload
Prevent the player from buffering video before playing.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-autostop.png" alt="Pperfect [X-Men] meme">
</details>

- `Apply to video type` - allows you to limit the application only to the "embed" player
- `Display preview thumbnail on video` - there is a bug that shows a black screen black-screen, if this bothers you, you can replace it with a video preview image
- `Apply if URL references a comment` - why buffering a video if the link leads to a specific comment?

**Known bug!**: Does not work in google drive. Broken load video.

***
###### [embed-popup]
### Open small embedded in Pop-ups
Sometimes the only way to view something in a video is to open it in a pop-up window.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/embed-popup.png">
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/embed-popup2.png">
</details>

- `If the width iframe is smaller` - embed width at which the Pop-up will open. If control buttons are visible on the player panel, this is at least not bad.

***
###### [player-quick-buttons]
### Custom player buttons
Possibility to select additional buttons in the player.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-quick-buttons.png">
</details>

List of available buttons:
* quick-quality - Does not apply to the next videos. Unlike property "Save manually selected for the same tab" in [similar plugin](#video-quality)
* toggle speed - Toggle video speed. If the initial video speed is different from the default. Switch between default rate and initial
* screenshot - Take video screenshot
* picture-in-picture - [similar plugin](#player-pin-scroll)
* pop-up player - Open embed player in a new window.
* rotate - Rotate video.
* thumbnail - See video thumbnail

**Integration with YT-API**: Average (thumbnail button)

***
###### [theater-mode]
### Theater Mode
Switches the video player to the width of the screen.

Why do you need "Full-viewport mode" if there is a "Redirect to embedded"?
Answer: because some videos are blocked from viewing in embed.

Example images mode:
<details>
  <summary>Default:</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/theater-mode.png">
</details>

<details>
  <summary>Cinema:</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/theater-mode-cinema-mode.png">
</details>

<details>
  <summary>Full-viewport:</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-full-viewport-mode.png">
</details>

**Integration with YT-API**: Average (for "Default" mode)

***
###### [player-disable-fullscreen-scroll]
### Disable player scrolling in fullscreen mode
Disables the button and the ability to scroll down when the player is full screen

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-disable-fullscreen-scroll.png">
</details>

***
###### [player-fullscreen-mode]
### Auto full-screen on playback
When playing a video, the player switches to full screen mode

***
###### [subtitle-style]
### Subtitles (captions) style
Changes the subtitle style.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/subtitle-transparent.png">
</details>

***
###### [time-jump]
### Time jump
Skip time in seconds when press hotkeys. For example - manual skip the intro or ad inserts.
Or go to the next chapter. If they are marked in the description of the video or the first comment

***
###### [video-volume]
### Volume control
Allows you to change the volume.
Mouse control works only when the mouse is in the area of ​​the player.
Keyboard hotkeys everywhere except input elements.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-volume.png">
</details>

- `Default level` - startup level (0 - auto)
- `Hotkey` - hotkey options
- `Hotkey allow above 100%` - allows you to use hotkeys to enhance the sound. Helps if the video is too quiet. But this method distorts the sound due to overloading the audio level, so I recommend first trying another option `Disable loudness normalization`
- `Not keep muted state` - by default YouTube will save mute state and level globally for all next videos
- `Disable loudness normalization` - to prevent the video from being too loud, YouTube can selectively (for a some video) apply a double volume level to normalize the volume. Separately for the player itself and for the video itself. But sometimes it interferes by drowning out the volume level. This parameter synchronizes equalization for both volume types. Allowing you to (not always) increase (not decrease!) the volume without distortion.

***
###### [player-control-autohide]
### Hides the player control panel
Hides the video control panel until you hover over it with the mouse.

***
###### [player-float-progress-bar]
### Float player progress bar
Shows a miniature player progress bar when the player control panel is hidden.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-float-progress-bar.png">
</details>

***
###### [Player progress bar color]
### Player progress bar color

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-progress-bar-color.png">
</details>

***
###### [time-remaining]
### Remaining Time
Show the remaining time inside the player.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/time-remaining.png">
</details>

***
###### [video-screenshot]
### Take video screenshot

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-screenshot.png">
</details>

***
###### [video-unblock-region]
### Redirect video not available in your country
If you see an error 'is not available in your country'. It simply redirects the video to an external [service](hooktube.com). Only works if the video is restricted to more than one country.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-unblock-region.png">
</details>

**Integration with YT-API**: middle

***
###### [video-unblock-warn-content]
### Skip warn about inappropriate or offensive content
Bypass 'The following content may contain suicide or self-harm topics.' warn massage.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-unblock-warn-content.png">
</details>

***
###### [player-resume-playback]
### Resume playback time state
Stores the last playing time in the tab. On page reload, restoring the last progress time.

**Attention** [YouTube History](https://myactivity.google.com/activitycontrols/youtube) does the same.

***
###### [page-title-time]
### Show time in tab title
Show the current time of the video on the title. It makes sense if you are listening in the background and do not want to switch to the tab to find out how much time is left.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/page-title-time.png">
</details>

***
###### [embed-show-control-force]
### Force show control panel in embed
Forces showing the player control panel in embedded videos.

***
###### [player-resize-ratio]
### Player force resize 16:9
Fix "Flex player" size for 4:3 video.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/player-resize-ratio.png" width="740">
</details>

**Integration with YT-API**: Low


***
## THUMBS SECTION

###### [search-filter]
### Blocked channels
Blocks specified channels on the search page.

***
###### [thumbs-title-filter]
### Block thumbnails by title
Hides video thumbnails by title.

***
###### [thumbs-hide]
### Thumbnails filter
* Hide Shorts
* Min duration in sec (for regular video)
* Hide Premieres/Upcoming
* Hide Live now streams
* Hide 'Mix' thumbnails
* Hide watched

***
###### [thumbnails-title-normalize]
### Decapitalize thumbnails title
Limits the number of clickbait capital words in the title. Also shows the full length of the title.

***
###### [thumbs-watched]
### Mark watched thumbnails
Adds a frame for watched thumbnails.

***
###### [thumbs-clear]
### Thumbnails preview image
Removes the clickbait preview image at a specified moment (beginning, end, middle) in the video.

***
###### [thumbs-watch-later]
### Add "Watch Later" button on thumbnails (for feed page)
Adds shortcuts to the button that is in the dropdown menu.

***
###### [thumbs-not-interested]
### Add "Not Interested" button on thumbnails
Adds shortcuts to the button that is in the dropdown menu.

***
###### [thumbs-grid-count]
### Thumbnails count in row
Modifies the number of thumbnails displayed. Should change their size.

***
###### [thumbs-title-lang]
### Show titles original language 
Somehow YouTube translates some title thumbnails from the original title into the interface language. What causes confusion is when the language in the video is different from the title.


***
## COMMENTS SECTION

###### [comments-visibility]
### Collapse comments section
Disable/hide the comment block from the video page.

*   **comments_visibility_mode:** Controls how the comments section is handled.
*   **collapse:** The comments section is collapsed by default and can be expanded by the user.
*   **remove:** The comments section is completely removed from the page.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/comments-visibility.png" width="740">
</details>

***
###### [comments-dropdown]
### Dropdown comments section
Allows you to quickly look at the comments without losing focus on the video ([similar plugin](#player-pin-scroll)), and without wasting time scrolling

*   **_comments_dropdown_width:_** Sets the width of the dropdown comments section as a percentage of the screen width.
*   **comments_dropdown_hide_textarea:** Hides the comment input textarea in the dropdown.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/comments-popup.png">
</details>

***
###### [comments-sort]
### Comments sort
Adds a popup with a table of comments that can be sorted (click on table header). Default sorted by likes.

*   **comments_sort_clear_emoji:**  Removes emoji characters from comments.
*   **comments_sort_min_words:**  Filters out comments with fewer words than the specified minimum.  Set to 0 to disable.
*   **comments_sort_max:** The maximum number of comments to retrieve. 0 to disable.
*   **comments_sort_blocklist:** A list of words or usernames to block from appearing in the comments. Separate entries with commas, semicolons, or new lines.  Usernames should start with "@".

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/comments-sort.png" width="740">
</details>

**Known bug!**: Sometimes the button may not appear.

**System Load**: Average

***
###### [comments-expand]
### Expand comments
Auto click to "Read more" on comment. "Expand view reply" - show comments to a comment.

   *   **comments_expand_mode:**  Sets how comments are expanded.
       *   **always:** Comments are expanded automatically.
       *   **on hover:** Comments expand when the mouse hovers over them.
       *   **disable:** Comments are not automatically expanded.
   *   **comments_view_reply:** Sets how comment replies are expanded.
       *   **always:** Replies are expanded automatically.
       *   **on hover:** Replies expand when the mouse hovers over them.
       *   **disable:** Replies are not automatically expanded.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/comments-expand.png" width="740">
</details>

***
###### [square-avatars]
### Square avatars
Replaces round avatars with square ones.
It makes all user avatars (not only in comments) on YouTube square.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/square-avatars.png">
</details>

***
## DETAILS SECTION

###### [description-popup]
### Description section in popup
Allows you to quickly look at the description. Useful for small screens or long text descriptions.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/description-popup.png">
</details>

***
###### [video-title-hashtag]
### Title hashtag
Changing the hashtag display style in title video.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/video-title-hashtag.png">
</details>

***
###### [channel-videos-count]
### Show channel videos count
Displays the number of all uploaded videos by the channel.

_**Correct work may require a personal "YouTube API key"**_

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/channel-videos-count.png">
</details>

<details>
  <summary>**Known bug!**: Wrong order. First videos count.</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/channel-videos-count_wrong_order.png">
</details>

***
###### [description-expand]
### Expands video description
Opens a full text video description


<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/description-expand.png">
</details>

***
###### [video-date-format]
### Date format display
Shows the publication date of the video.

***
<del>
###### [ad-state]
### Show Ads info
Shows the number of integrated advertisements in the video timeline.

**Integration with YT-API**: Complete
</del>
***
###### [metadata-hide]
### Hide metadata
Cover link to games, movies, etc.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/metadata-hide.png">
</details>

***
###### [redirect-disable]
### Clear links from redirects
Clear external links from redirects.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/redirect-disable.png">
</details>

***
###### [description-timestamps-scroll]
### Disable scroll to top on click timestamps
When you click on links with time markers on the video page, you will no longer scroll to the player. Useful for example when selecting music in playlist.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/description-timestamps-scroll.png">
</details>

***
## DETAILS BUTTONS SECTION

###### [details-buttons-visibility]
### Buttons hide
Hide some buttons under the player.
Removes the text in the button to increase the number of displayed buttons.

<details>
  <summary>Example image (details-buttons)</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/details-buttons-visibility.png">
</details>

<details>
  <summary>Example image (details_button_no_labels)</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/details_button_no_labels.png">
</details>

***
###### [auto-likes]
### Auto-like
Automatically like videos at viewing threshold.

***
###### [return-dislike]
### Show dislike count
Displays likes via [returnyoutubedislike.com](https://returnyoutubedislike.com/).

***
###### [transcript]
### Show transcript
Automatically show video transcript block.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/transcript.png">
</details>

***
###### [save-to-playlist]
### Add sort/filter to "Save to playlist" menu
Add sort/filter to "Save to playlist" menu.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/save-to-playlist.png">
</details>

***
## SIDEBAR SECTION

###### [related-visibility]
### Collapse related section
Collapse/removes the related block (vertical video list on the right) from the video page.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/related-visibility.png">
</details>

***
###### [livechat-visibility]
### Collapse livechat 
Collapse/removes the livechat block from the video page.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/livechat-visibility.png">
</details>

***
###### [livechat-toggle-mode]
### "Livechat" mode instead of "Top chat"
Extends the playlist to the entire visible height of the screen

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/livechat-toggle-mode.png">
</details>

***
###### [sidebar-thumbs-channel-link-patch]
### Fix channel links in sidebar
By default, the YouTube sidebar does not allow you to go to the channel page, but only to the video itself.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/sidebar-thumbs-channel-link-patch.png">
</details>

**Attention** The plugin is very fragile. And strongly tied to the current revision of YouTube

**Integration with YT-API**: Complete

***
###### [move-to-sidebar]
### Move to sidebar
Allows you to move some sections from the sidebar.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/move-to-sidebar.png">
</details>

***
## PLAYLIST SECTION

###### [playlist-collapse]
### Collapse playlist
Collapses the playlist section on load

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/playlist-collapse.png">
</details>

***
###### [playlist-toggle-autoplay]
### Add playlist autoplay control button
Allows you to disable autoplay for open playlists

**Integration with YT-API**: Complete

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/playlist-toggle-autoplay.png">
</details>

***
###### [playlist-reverse]
### Add playlist reverse order button 
Allows you to play the playlist in chronological order.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/playlist-reverse.png">
</details>

***
###### [playlist-duration]
### Show playlist duration
Summarizes the total time of available videos in the playlist.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/playlist-duration.png">
</details>

**Attention** only works with playlists that have an end or are not very large.

**Integration with YT-API**: High

**Known bug!**: Incorrect work with large playlists

***
###### [playlist-extended]
### Playlist extended section
Extends the playlist to the entire visible height of the screen

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/playlist-extended.png">
</details>

***
## HEADER SECTION

###### [page-logo]
### YouTube logo
Change to a custom YouTube logo link. For example, change the link to a channel that interests you or [subscriptions page](https://www.youtube.com/feed/subscriptions)

*   **URL:**  The URL to which the YouTube logo should link.  This should be a valid URL.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/page-logo.png" width="740">
</details>

***
###### [search-query]
### Search filters
Overrides the default search options.

*   **Sort by:**  Allows you to sort search results by relevance, upload date, view count, or rating.
*   **Upload date:**  Allows you to filter search results by upload date (last hour, today, this week, this month, this year).

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/search-query.png" width="740">
</details>

***
###### [header-compact]
### Compact header
Makes the YouTube header more compact (short) by reducing its `headerHeight`.

It includes some compatibility fixes for other plugins like "[player-indicator](#player-indicator)" and "[theater-mode](#theater-mode)".

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/header-compact.png" width="740">
</details>

***
###### [header-unfixed]
### Header unfixed
Header scrolls with the page. Useful for smaller screens.

*   **Scroll after header:** If enabled, the page will scroll down slightly after the header becomes unfixed. This is useful on smaller screens where the header might cover some content when it's not sticky.
*   **Hotkey toggle:** Allows you to toggle the "unfixed" state of the header using a hotkey.  Select the desired hotkey from the dropdown.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/header-unfixed.png" width="740">
</details>

**Integration with YT-API**: Average

***
###### [subscriptions-home]
### Redirect from home page to subscriptions page
It automatically redirects you from the YouTube home page to your subscriptions page.
If "YouTube History" is disabled, [home page](https://www.youtube.com/) becomes useless.

<details>
  <summary>Example image</summary>
  <img src="https://raw.githubusercontent.com/raingart/Nova-YouTube-extension/gh-pages/wiki_images/subscriptions-home.png" width="">
</details>