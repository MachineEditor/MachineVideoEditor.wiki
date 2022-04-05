**Face Similarity** sort is used to sort pictures containing Faces based on how similar they are between each other, which can help in data preparation for DFL use.

An example:
Say you have frames that have multiple people in them and extract faces from those frames, but you're only interested in one of the people from frames. You could now use Face Similarity sort to easily remove other people's faces from your set. 

**note: _all the pictures on this page are made in MVE 0.7.9_**


## Starting Face Similarity sort
Open your set of images (faces) in MVE, and under Sort select Face Similarity NVIDIA.  
If you do not see Sort options available, first go to Detection Management in the side bar (on the right side of the screen) and switch from Frames to Faces, as shown in the picture below.  
![starting Face Similarity Sort](https://user-images.githubusercontent.com/89796584/161732059-20b63442-97e5-4921-ba42-0bdcf2ae0579.png)

Please note that Face Similarity sort is memory intense, and the RAM usage will quickly rise with the number of pictures you want to sort. If your set is big, the recommendation would be to split pictures in sets of up to 20k pictures.

## Frame Group Viewer interface
Once your sort finishes, you'll be presented with Frame Group Viewer, like in the picture below.  
![Frame Group Viewer](https://user-images.githubusercontent.com/89796584/161732061-4d86d36d-6e11-41b9-995f-442bf5528c89.png)  

Important parts of this interface are:
* Group threshold (marked in red; top-right corner)
* grouped up pictures (one of them marked in orange; 12 groups showed in the picture, four per row in 3 rows)
* group options - Delete, Select, and Show Group Faces (marked in yellow; each group has those 3 buttons)
* slider up-down (marked in lime; one the right edge)
* main two options - Close, and Process (marked in blue; bottom-left)

### Group threshold
This is the slider with which you control how strict the similarity grouping is. The basics can be explained via the following chart:  
![Group threshold](https://user-images.githubusercontent.com/89796584/161732058-3b76d0d1-77fa-4069-94b0-6a14e7e19c46.png)  
At setting 0.5 you will have only a few pictures per group, while at setting 10 you will probably be presented with all the pictures in a single group (which is probably not very useful).

To see an example of increasing the slider (pushing to the right) click on the following link:
[image example](https://cdn.discordapp.com/attachments/730639943889584138/918181121022361630/unknown.png)  
Please note the increase in number of pictures in frames, and the significant reduction of groups (no slider in the right picture).


...to be continued...



***
Face Similarity sort is based on a VGG Face Descriptor implementation from [Keras-VGGFace2-ResNet50](https://github.com/WeidiXie/Keras-VGGFace2-ResNet50).  It is available under [Creative Commons Attribution License](https://creativecommons.org/licenses/by-nc/4.0/).