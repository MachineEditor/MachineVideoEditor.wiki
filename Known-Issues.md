Here you'll find the known issues in MVE for versions so far

## 0.8.1
* Nvidia Face Similarity sort is not working
> possible workaround: use a different version (ie 0.7.9)  
[fixed in 0.8.1.1]
 <br/>

## 0.8.0
* starting plugins does not work (but they can be installed)
> workaround: go to plugins directory `MachineVideoEditor-0.8.0-win\resources\external\plugins` and edit the configuration file `plugins.info` using a text editor, to include `"pluginType":"container"` <br/>
example: `"codeFolder":"DFDNet\project","pluginType":"container","configFilePath":"DFDNet\config.info"`
* turning off network align and editing will make the alignments jump the right edge of the frame
> possible workaround: before turning off network align, save Face Data, and restart MVE
* navigating in face editor to a frame face can edit a deleted face
> select that frame and do "Permanently remove selected" to remove any deleted face
* not an issue, but additional logic on helper window location is required
> added in 0.8.1
 <br/>

## 0.7.9
* When exporting faces from Frames using MVE, faces have wrong parent name in metadata
> possible workaround: rename parent frames (by adding _0) or use a different version of MVE <br/>
[fixed in 0.8.0]
* Plugin installation and use from MVE not working
> install those tools separately <br/>
[partially fixed in 0.8.0]
 <br/>

## 0.7.8
* Plugin installation and use from MVE not working
> install those tools separately <br/>
[partially fixed in 0.8.0]
* approximate doesn't work
 <br/>