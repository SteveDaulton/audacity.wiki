## Introduction:
''Quick Play'' is a long-standing feature of the Audacity Timeline (see: http://manual.audacityteam.org/o/man/timeline.html). While this simple feature provides a quick and simple way to play any part of a project (simply click on the Timeline at the point where you want playback to begin), it has developed a couple of bugs, and currently only provides a very basic "play from here" facility. The aim of this branch is to fix the bugs and to extend the functionality to give users a better and more feature rich experience.

### Bugs
*  Bug 802 - Recording is interrupted/halted by clicking in Timeline when one project window is open.
Fixed. Revision 13797.
*  Bug 385 - Quick play intuitiveness and safety.
Much of this problem is due to poor discoverability and lack of visual feedback to the user. In my opinion it is partially addressed by the fix to bug 802 but this branch aims to improve this aspect further.
* Bug 704 - Timeline arrowheads to create play region at cursor prevent click play and don't play on releasing drag.
*  Bug 746 - COMMAND + click (or drag) to Play Cut Preview does not function.  
_**I'm not on Mac, so patches / suggestions for how to fix this are most welcome.**_
*  Bug 912 - Timeline Quick Play removes Play Lock region

### Enhancements:
* Discoverability.  
Add (helpful) Tooltips when mouse is over the timeline
* Aligning with audio position.  
* * Currently it is difficult to click in precisely the right place on the timeline because of the distance between the mouse pointer and the audio waveform. This will be improved by drawing a vertical line down from the timeline across the tracks.  
* * Add "snapping to clips and labels".  
* Enhancements for creating loops (see below)

### Enhancements for creating loops.
Currently this is one (popular) aspect of audio editing that Audacity provides little assistance with. We now have the "CTRL+[" and "CTRL+]" shortcuts which are a big help when matching the start and end of the selection, but in other respects Audacity's behaviour tends to be quite irritating when attempting to create "seamless" loops.

#### Examples of poor behaviour:
* Loop play always starts playback from the start of the looped section. While this is OK for short loops, it is very cumbersome when testing a loop that is, say, over a minute duration.
* The looped selection cannot be adjusted without stopping playback.
* Loop play from "Quick Play" always loops the entire project. There is no "Quick Loop Play" from the Timeline.
* When zoomed in on the end of a selection to adjust the end of the loop, playback will, by default, scroll the window, so losing the view position. To turn this behaviour on / off requires changing preferences  
"**Edit > Preferences > Tracks > Update display while playing**"  
This is very disruptive to a smooth workflow.

# Enhanced Timeline Quick Play user documentation:

## Video Demonstration.
A video demonstrating some of the new Timeline Quick Play behaviour and features can be seen here:
https://www.youtube.com/watch?v=kbILpkHAfaQ&feature=youtu.be  
Note that this is an early version and further refinements have been made since the video was posted.

## Right Click menu.
Right click on the Timeline gives access to options that are convenient when using Timeline Quick Play, via a short popup menu.

![Right Click Timeline menu](https://lh3.googleusercontent.com/-v1MiFDY-Is4/VSaYj2khUrI/AAAAAAAAAxI/JyZV1_WMlBY/w232-h149-no/right-click-menu.png)

#### Enable dragging selection
When disabled (default), left click and drag on the end of the play region adjusts the play region only. The current selection is unaffected.  
When enabled, left click and drag on the end of the play region adjusts both the play region and the selection together.  
This feature is particularly useful when finding the right place for a seamless loop.

#### Disable Timeline Tooltips
While the (new) Timeline tooltips are useful for indicating whether Timeline Quick Play is available (Timeline Quick Play is disabled during recording for safety reasons), and makes Timeline Quick Play more discoverable, for experienced users the tooltips can get in the way. This option allows the user to turn off the Timeline tooltips when not needed. These tooltips are enabled by default.

#### Do not scroll while playing
This option is primarily aimed at users that are making loops, and addresses the inconvenience of this option previously only being available in _"Edit > Preferences > Tracks > Update display while playing"_

#### Lock Play Region
The concepts of "locking the play region" and "quick play" conflict (hence bug 912). The default behaviour provides a workable compromise in most situations, but in some situations it is necessary to be able to turn the play region lock on or off. In particular, the idea of dragging the selection along with the play region makes no logical sense when the play region is locked. "Play Region > Lock" and "Enable dragging selection" are therefore mutually exclusive.

## Using Timeline Quick Play
Timeline Quick Play provides a quick and convenient means to initiate playback from any point within the current project.

### Clicking on the Timeline:
* **Left Click:** Play from the time position of the mouse pointer when clicked.
* **Shift + Left Click:**
* 1. **within a selected region:** Loop play the selected region, starting from the position of the mouse pointer.
* 2. **not in a selected region;** Loop play the project, starting from the position of the mouse pointer.
* **Right Click:** Opens the Timeline Quick Play menu.

### Click and drag:
* **Left Click and drag:** Creates a temporary play region. Playback begins when the left mouse button is released.
* **Shift + Left Click and drag:** Creates a temporary play region. Playback begins when the left mouse button is released. Playback of the temporary play region repeats (loops) until the play region is changed or playback is stopped (for example by pressing the spacebar).
* **CTRL + Left Click and drag:** This is similar to the "Cut Preview". A temporary "quick-play region" is created, though in this case playback starts a few seconds before the start of the region, then skips over the "quick-play region" and plays a few after the defines region. The duration of playback before / after the "quick-play region" is set in _**Edit > Preferences > Playback > Cut preview**_.

### Adjusting the Quick Play region:
While Timelaine Quick Play is playing, the Quick Play region may be adjusted by clicking and dragging one or other end of the Quick Play region. Playback then restarts from the (new) start of the Quick Play region. If the Shift key is held down while adjusting the Quick Play region, loop-playback will restart from the (new) start of the Quick Play region.

### The "selection":
By default, the selection (if one exists) is not affected. This default behaviour may be changed by selecting the "_**Enable dragging selection**_" right-click menu option. When dragging the selection is enabled, the Quick Play region will also create or adjust the selection. The selection persists after Quick Play has stopped.

To revert to the default behaviour, select "_**Disable dragging selection**_" in the right-click menu.

Note that dragging the selection cannot be enabled if the play region is locked.

### Locked Play Region:
Audacity allows the play region to be locked (see [here in the manual.](http://manual.audacityteam.org/o/man/edit_menu.html#play_region)). While a play region is locked, Timeline Quick Play will temporarily override the lock allowing Quick Play to be used and will immediately restore the lock when the left mouse button is released. 

It is assumed that if the play region is locked that the user wants the play region to be locked, therefore Timeline Quick Play only acts in its "temporary" mode and selection dragging is disabled. To enable dragging the selection, the play region may be conveniently unlocked via the right-click menu.

## The "killer" application - Creating a seamless loop:
Assuming that the Audacity project includes audio that can be looped seamlessly (some audio, such as a "Chirp" cannot be looped seamlessly);  

1. Make an approximate selection of the audio to be looped.  
2. Select "Enable dragging selection" in the right click context menu.  
3. Shift + Left Click within the selection to loop play the selection.  
4. Shift + Left Click and drag the start/end of the selection as necessary to adjust the selection closer to "seamless" looping positions.  
5. If necessary, zoom in on the start / end positions to make adjustments to the play region and selection.
* Note that if zooming in causes the selected region to extend beyond the visible track area, Audacity will, by default, cause the waveform to scroll. The scrolling behaviour can be disabled from the right click context menu.  
6. While zoomed in, use **Ctrl + [** and **Ctrl + ]** to view the start / end of the selection.  
7. If a long selection is being looped, playback may be stopped at any time by pressing the spacebar, then Quick Loop Playback may be restarted from a short way before the end of the selection with **Shift + Click** on the Timeline.

When the selection loops seamlessly, playback may be stopped (spacebar or Stop button) and the selection exported or trimmed as required (**CTRL + T** to trim to the selection).

Seamless loops should normally be exported in a lossless format such as WAV. Note that seamless loops should NOT be exported in MP3 format because encoder/decoder overall delay is not defined, which means there is no official provision for gapless playback. If a compressed file format is required, try Ogg Vorbis (though understand that because Ogg Vorbis is a lossy format, the encoded audio is not exactly identical to the original audio. Ogg Viorbis loops will generally perform acceptably provided that the start / end of the loop are at [zero crossing points](http://en.wikipedia.org/wiki/Zero_crossing).