**Here we'll attempt to explain some of the MVE's functionality.**

The plan is to expand this page in the future with more examples.

***

## _MVE from scratch_ tutorial
[Machine Video Editor: From Scratch Tutorial](https://www.youtube.com/watch?v=1lhtGVnom9A), video by  **Jackmjedi** <br/>
Check the useful Timestamps in the video's description

***

## Video Extractor
Video extractor or video editor is used primarily for video slicing and video data extraction.  
To access this component left click on a video file in the project tree.

**Links:**
* For more information check out its dedicated page on this wiki:  
https://github.com/MachineEditor/MachineVideoEditor/wiki/Video-Extractor  
* [Video showcasing the use of Video Extractor](https://streamable.com/6u5waw)

***

## Set Creator
Set creator is a tool for set creation and analysis.

**Links:**
* For more information check out its dedicated page on this wiki:  
https://github.com/MachineEditor/MachineVideoEditor/wiki/Set-Creator
* [Video showcasing Set Creator](https://streamable.com/kx7q2x)

***

## Segmentation Editor
Segmentation editor is used for drawing and editing segmentation face masks.

**Links:**
* For more information check out its dedicated page on this wiki:  
https://github.com/MachineEditor/MachineVideoEditor/wiki/Segmentation-Editor
* [Video showcasing  Segmentation Editor](https://streamable.com/8yii4y)

***

## Fixing XSeg workflow
* Short video (at x4 speed) showcasing how to fix your XSeg masks: https://streamable.com/no5qhz

**Basics explained:**
1. open your project directory (File > Open Folder)
2. open your faces/heads (left click on Open Images in the project tree)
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

## Blur Sort
* Short video showcasing blur sort combined with grouping by yaw to sort same facial features (sort is not perfect, but it can help):  
https://streamable.com/lubtab
<br/>

## Random useful notes
 - unlisted shortcuts: delete selected images can with done with a DEL key and you can close the seg/align editor with ESC
 - align/seg editor has full shortcut support listed in the tooltips and from the latest version they can be reassigned
 - above images there are 2 buttons 1 is add to selection from start or last selected to current, other is unselect all 
 - right click folders in project tree will give you options to create folder, open folder in windows explorer and more folder options
 - top 2. from right toggle icon will make seg/align editor open on left face click