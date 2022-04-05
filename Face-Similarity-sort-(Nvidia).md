Face Similarity sort is based on a VGG Face Descriptor implementation from [Keras-VGGFace2-ResNet50](https://github.com/WeidiXie/Keras-VGGFace2-ResNet50).  It is available under [Creative Commons Attribution License](https://creativecommons.org/licenses/by-nc/4.0/).

**Face Similarity** sort is used to sort pictures containing Faces based on how similar they are between each other, which can help in data preparation for DFL use.

An example:
Say you have frames that have multiple people in them and extract faces from those frames, but you're only interested in one of the people from frames. You could now use Face Similarity sort to easily remove other people's faces from your set. 


### Starting Face Similarity sort
Open your set of images (faces) in MVE, and under Sort select Face Similarity NVIDIA.  
If you do not see Sort options available, first go to Detection Management in the side bar (on the right side of the screen) and switch from Frames to Faces, as shown in the picture below.  
![starting Face Similarity Sort](images/NVFS/NVFS1.png)

Please note that Face Similarity sort is memory intense, and the RAM usage will quickly scale with the number of pictures you want to sort. If your set is big, the recommendation would be to split pictures in sets of up to 20k pictures.

### Frame Group Viewer interface
Once your sort finishes, you'll be presented with Frame Group Viewer.
