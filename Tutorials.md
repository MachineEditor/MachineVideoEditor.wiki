**Here we'll attempt to explain some of the MVE's functionality.**

**Plan is to expand this page in the future with more examples.**

***

# _MVE from scratch_ tutorial
[Machine Video Editor: From Scratch Tutorial](https://www.youtube.com/watch?v=1lhtGVnom9A), video by  Jackmjedi <br/>
Check the useful Timestamps in the video's description

***

# Video Extractor
Video extractor or video editor is used primarily for video slicing and video data extraction.  
To access this component left click on a video file in the project tree.

**Links:**
* [Video showcasing the use of Video Extractor](https://streamable.com/6u5waw)
* [Text Guide on Google Docs](https://docs.google.com/document/d/1OzSN-vHsdTWQtS9jDI0QSYlDbfPPhjgVh9W6WIx1oHs/)

**Notes:**
* Video player and extractor are limited in formats and codecs they can extract from and/or play to the ones that work in Chrome web browser (h264, VP8, and similar) 
* If you want the extracted frames to be formatted as a numerical sequence (ie 00001.png, 00002.png, etc) you need to go into File settings and change the padding at the bottom to 5 or the length of files you want. This should be automatically set for new users, don’t forget to set the same when using a rename function.

**Keybindings:**
* Play/Pause - space
* Stop - W
* Move back - S
* Move back 10s - A
* Move forward - D
* Move forward 10s - F
* Toggle mute - M
* Delete segment - E
* Start segment - E
* Cancel segment - Esc
* End segment - Q
* Previous scene - X
* Next scene - C
* Move scene to segments - V

## Segments
Segments are parts of the video a user can determine for later extraction video or image extraction. Video segment controls are located under the video track, manipulation or extraction is done through segment sidenav.  
![Segments](insertURL)

## Scene bar
Scene bar shows detected video scenes.  
Scenes are detected with [PySceneDetect](https://pyscenedetect.readthedocs.io/en/latest/) tool that is in the external directory in the editor.  

Scenes track info is displayed when there is at least one scene detected and they can be saved or loaded from the project database. Scenes are differently color coded and setup is done through scene sidenav while navigation is done through a control under the scene track. You can’t directly extract a scene but you can add it to segments which allow extraction.
![Scene Bar](insertURL)

## Main sidenav
Main side nav was meant for basic deep fake creation and it still has those basic functions but will get replaced in the future. It features video to frames where you can specify the format and custom frame rate. It can merge video with an audio file and extract audio from a video. Input video in all situations is current opened video.

## Segment sidenav
Segment sidenav offers navigation and extraction methods. It has a list of user created segments with start time and durations, buttons next to it are x for remove and magnifier for video player zoom, if the segment is zoomed to zoom out there will be a magnifier under the video next to video length.  
There are 2 types of extraction to frames or to video clips.

### Frame extraction
For frame extraction set output folder, image extension and optionally set the extraction framerate. Extracted frame name format is based on settings for frame extractions. Multiple segments will be enumerated in order so new segment extraction will start at the number where previous ended.

### Video extraction
Set clip output folder and a base name, segments will get extracted as clip name + number with a default extension of mp4.

## Scene sidenav
Scene sidenav is used for scene detection and management. Scene form is based on parameters used by py scene detect scripts. Scenes can be saved into the database, it’s something that can be done in this menu.  
Toggle show scenes will display a list of scenes similarly to segment list, scenes have their start time and duration displayed. Pressing x will remove the scene from the list and pressing the magnifier will focus that scene.	

## Video filter sidenav
Filter sidenav has common video filters that are useful in deepfake process, denoise, deinterlace and sharpened and they are executed in listed order. Detailed filter information is available at FFmpeg documentations, available filter names will match ones in the documentations.


***

# Set Creator
**Links:**
* [Text Guide on Google Docs](https://docs.google.com/document/d/1Wh3Px_WiQYBzVw_Jz5HFT0xG2Y5ZQSKjxLNs7uJBJfE/)
* [Video showcasing Set Creator](https://streamable.com/kx7q2x)

***

# Segmentation Editor
**Links:**
* [Text Guide on Google Docs](https://docs.google.com/document/d/1RS2LIw2DhMAhZxXyn3yG4FHrOKsU8Hg5hjg5O4Ual7Q/)
* [Video showcasing  Segmentation Editor](https://streamable.com/8yii4y)

***

# Fixing XSeg workflow
* Short video (at x4 speed) showcasing how to fix your XSeg masks: https://streamable.com/no5qhz

**Basics explained:**
1. open your project directory (File > Open Folder)
2. open your faces/heads
3. load your embedded data (Detection Management > set to Face > **Import face data**)
4. click to show XSeg masks
5. find an image with problematic masks and open Face Editor (switch to Segmentation if it is at Landmarks)
6. use Drawing Brush and/or Erase Brush and/or other tools to apply needed changes
7. repeat for other problematic masks as needed
8. click **Embed Mask Polygons** to save your changes
9. select where your Xseg model is and click **Train XSeg**
10. follow on screen prompts
11. once you're happy with how trained masks look in the preview end training to save the model
12. click **Apply XSeg** in MVE - that will save the newly trained masks on your faces/heads
13. if needed, repeat steps 3 to 12 again

***

# Blur Sort
* Short video showcasing blur sort combined with grouping by yaw to sort same facial features (not perfect, but can help: https://streamable.com/lubtab
<br/>

# Random useful notes
 - unlisted shortcuts: delete selected images can with done with a DEL key and you can close the seg/align editor with ESC
 - align/seg editor has full shortcut support listed in the tooltips and from the latest version they can be reassigned
 - above images there are 2 buttons 1 is add to selection from start or last selected to current, other is unselect all 
 - right click folders in project tree will give you options to create folder, open folder in windows explorer and more folder options
 - top 2. from right toggle icon will make seg/align editor open on left face click