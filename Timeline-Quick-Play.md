## Introduction:
''Quick Play'' is a long-standing feature of the Timeline Audacity (see: http://manual.audacityteam.org/o/man/timeline.html). While this simple feature provides a quick and simple way to play any part of a project (simply click on the Timeline at the point where you want playback to begin), it has developed a couple of bugs, and currently only provides a very basic "play from here" facility. The aim of this branch is to fix the bugs and to extend the functionality to give users a better and more feature rich experience.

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
** Currently it is difficult to click in precisely the right place on the timeline because of the distance between the mouse pointer and the audio waveform. This will be improved by drawing a vertical line down from the timeline across the tracks.
** Add "snapping to clips and labels".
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

## Video Demonstration.
A video demonstrating some of the new Timeline Quick Play behaviour and features can be seen here:
https://www.youtube.com/watch?v=kbILpkHAfaQ&feature=youtu.be  
Note that this is an early version and further refinements have been made since the video was posted.

## Right Click menu.
![Right Click Timeline menu](https://lh3.googleusercontent.com/-v1MiFDY-Is4/VSaYj2khUrI/AAAAAAAAAxI/JyZV1_WMlBY/w232-h149-no/right-click-menu.png)