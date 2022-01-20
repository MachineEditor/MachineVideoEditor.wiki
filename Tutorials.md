**Here we'll attempt to explain some of the MVE's functionality.**

**Plan is to expand this page in the future with more examples.**

***

<br/>

# _MVE from scratch_ tutorial
[Machine Video Editor: From Scratch Tutorial](https://www.youtube.com/watch?v=1lhtGVnom9A), video by  Jackmjedi <br/>
Check the useful Timestamps in the video's description
<br/>

# Video Extractor
**Links:**
* [Text Guide on Google Docs](https://docs.google.com/document/d/1OzSN-vHsdTWQtS9jDI0QSYlDbfPPhjgVh9W6WIx1oHs/)
* [Video showcasing the use of Video Extractor](https://streamable.com/6u5waw)

**Notes:**
* Video player and extractor are limited in formats and codecs it can play and extract from to the ones that work in Chrome web browser (h264, VP8, and similar) 
* If you want the extracted frames to be formatted as a numerical sequence (ie 00001.png, 00002.png, etc) you need to go into File settings and change the padding at the bottom to 5 or the length of files you want. This should be automatically set for new users, don’t forget to set the same when using a rename function.
<br/>

# Set Creator
**Links:**
* [Text Guide on Google Docs](https://docs.google.com/document/d/1Wh3Px_WiQYBzVw_Jz5HFT0xG2Y5ZQSKjxLNs7uJBJfE/)
* [Video showcasing Set Creator](https://streamable.com/kx7q2x)
<br/>

# Segmentation Editor
**Links:**
* [Text Guide on Google Docs](https://docs.google.com/document/d/1RS2LIw2DhMAhZxXyn3yG4FHrOKsU8Hg5hjg5O4Ual7Q/)
* [Video showcasing  Segmentation Editor](https://streamable.com/8yii4y)
<br/>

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
<br/>

# Blur Sort
* Short video showcasing blur sort combined with grouping by yaw to sort same facial features (not perfect, but can help: https://streamable.com/lubtab
<br/>

# Random useful notes
 - unlisted shortcuts: delete selected images can with done with a DEL key and you can close the seg/align editor with ESC
 - align/seg editor has full shortcut support listed in the tooltips and from the latest version they can be reassigned
 - above images there are 2 buttons 1 is add to selection from start or last selected to current, other is unselect all 
 - right click folders in project tree will give you options to create folder, open folder in windows explorer and more folder options
 - top 2. from right toggle icon will make seg/align editor open on left face click