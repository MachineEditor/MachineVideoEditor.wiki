Face Graph, also known as Heatmap, is a useful feature that shows you the distribution of your pictures across pitch and yaw.  
![heatmap](https://user-images.githubusercontent.com/89796584/171199026-294779df-48fe-41f9-b2ff-d08e34a6897f.png)

Brighter colors signify more Faces within specific Pitch and Yaw angles, while completely dark field with no light border means there is no pictures of that Pitch-Yaw combination.

---

### Opening Face Graph
To access Face Graph, you need to:
1. open Faces (often in `\aligned\`)
2. open `Detection Management` from the side menu, make sure `Face` is selected in Image Information
3. load face data [this will take some time]
4. click `Open face graph`

![Import_face_data](https://user-images.githubusercontent.com/89796584/171202092-51d27f8e-0add-43cf-8f04-f7a4b111dd47.png)  
![open_face_graph](https://user-images.githubusercontent.com/89796584/171201487-f2130cd9-c55d-41cf-b002-69d44d2963fb.png)

<br/>

### Using Face Graph
The use is pretty simple - click on any of the boxes that have a border to see Faces of that specific Pitch and Yaw combination


You can also use the buttons on the bottom of the **Face graph** for extra options:  
![face_graph_options](https://user-images.githubusercontent.com/89796584/171205130-63ccbae6-1092-4afa-88af-e9619f911126.png)

From left to right:
* **Toggle mirroring yaw angles** - treat -X yaw angle the same as +X angle  
![yaw_mirroring](https://user-images.githubusercontent.com/89796584/171205710-30d8efbc-160e-4a38-84be-b7a9994692e4.png)
* **Toggle showing only yaw angles** - ignores pitch angles, and gives you a 1D graph  
![ignore_pitch](https://user-images.githubusercontent.com/89796584/171206326-a3955f4a-ea71-4a11-9a4b-070b9916196d.png)  
> it is possible to combine both mirroring and showing only yaw angles
* **Clear search filter frames** - if you clicked on one of the boxes, use this to reset selection and again see all Faces  
> option is grayed out until you click on one of the boxes
* **Make control transparent** when not mouse hovering over it - makes Face Graph transparent when you move your mouse away from it so you can see the picture that would potentially be blocked by it  
![transparent](https://user-images.githubusercontent.com/89796584/171207366-426a52ce-723e-4f12-b0ba-67a811f1c7f8.png)
* **x1.5 modified spread** - multiplies all angle values by 1.5 (for sorting purposes only) to better differentiate the pictures (results in a face graph that looks much more spread)  
![spread](https://user-images.githubusercontent.com/89796584/171209182-f4a7d072-b50e-4a97-a2fd-212a9e20bda4.png)


There is also a _minimize_ button to hide Face Graph (while still using its functionality) located on the left-edge of Face Graph:  
![minimize](https://user-images.githubusercontent.com/89796584/171208003-c5b49241-c4cd-43c5-ab9a-5b4ba2cb8651.png)

To re-open Face Graph after you minimized it, click on the button that is now next to the side-menu:  
![image](https://user-images.githubusercontent.com/89796584/171208426-7de8d3c0-5017-426f-9c65-e90467fb2450.png)




