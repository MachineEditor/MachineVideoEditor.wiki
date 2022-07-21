The **DFL Train Data Tracker** is intended to help you track the changes in your DeepFaceLab trained model between various iterations.  
You can export a snapshot of your current model, train some more, export a new snapshot, and then use this tool to compare and easily see the changes between different model iterations.

<br/>

**Please note:** This feature requires the use of the [community DFL fork](https://github.com/MachineEditor/DeepFaceLab), and is only available in MVE 0.9.0 or later.
> currently this is only available in this branch: https://github.com/MachineEditor/DeepFaceLab/tree/training-state but it should be merged into main soon

<br/>

---

## Preparing model state history
Before you can make use of the **Train Data Tracker**, you first need to export `model state history` by using `--gen-snapshot` flag.  
For example, if using the `.bat` file for SAEHD training, it could look something like this:  
![model_state_history_bat](https://user-images.githubusercontent.com/89796584/180161754-ab237f17-e912-4c71-8598-df0b3b75fe2e.PNG)  
As you can see in the picture, only lines 10 and 11 are different compared to `6) train SAEHD with auto-gen-conf.bat`

For more information, visit the article on MVE-DFL fork wiki:  
[Exporting training data snapshots](https://github.com/MachineEditor/DeepFaceLab/wiki/Exporting-training-data-snapshots)

<br/>

## Accessing Train Data Tracker
To access this feature go to `Tools > DFL Train Data Tracker` from the main MVE menu (on top).

You will be presented with a split screen interface:  
![ts_split_interface](https://user-images.githubusercontent.com/89796584/180161958-53bee320-07cf-4674-a294-92e0a01af652.png)

And you start using the feature by loading the model state history (which you prepared <link>)
(another image)
> known issue: progress bar will not update until you left click anywhere within MVE, but that is just a visual issue - loading happens normally with or without the click.

<br/>

## Interface explained