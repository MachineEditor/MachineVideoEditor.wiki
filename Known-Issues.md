Here you'll find the known issues in MVE for versions so far

## 0.8.0
* starting plugins does not work (but they can be installed)
> possible workaround: edit plugin's config to include `"pluginType":"container"` <br/>
example: `"codeFolder":"DFDNet\project","pluginType":"container","configFilePath":"DFDNet\config.info"`

## 0.7.9
* When exporting faces from Frames using MVE, faces have wrong parent name in metadata
> possible workaround: rename parent frames (by adding _0) or use a different version of MVE <br/>
[fixed in 0.8.0]
* Plugin installation and use from MVE not working
> install those tools separately <br/>
[partially fixed in 0.8.0]

## 0.7.8
* Plugin installation and use from MVE not working
> install those tools separately <br/>
[partially fixed in 0.8.0]