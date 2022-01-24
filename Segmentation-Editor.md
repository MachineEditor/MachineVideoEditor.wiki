**Segmentation editor is used for drawing and editing segmentation face masks.**  
There are 4 ways for segmenting an image:
1. manual drawing
2. landmark masks
3. segmentation model mask 
4. filtering a color range.

## Links
* [Video showcasing  Segmentation Editor](https://streamable.com/8yii4y)

## Keybindings
* Increase/decrease brush size - CTRL + mouse wheel
* Increase/decrease opacity - Shift + mouse wheel
* Undo - Z
* Redo - Y
* Brush - Q
* Eraser - W
* Add Polygon tool - A
* Erase Polygon tool - S
* Reset mask - R
* Copy mask - C
* Paste mask - V
* Paste mask from previous frame - X
* Zoom image - mouse wheel over image
* Move image - hold middle mouse button over image

## Segmentation filters
Segmentation filters is a list of filters that can remove or add part of the segmentation mask.  
There are 3 default filters:  
1. **load** which contains the previous saved mask
2. segmentation model and its options are shown in the segmentation panel
3. draw filter mask

Filters are calculated going from top to bottom, filter ordering can be changed via drag-and-drop, like in this picture  
![Filter drag and drop](images/segmentation/filter_ordering.png)  

