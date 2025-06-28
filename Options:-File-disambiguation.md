Sanchez uses the `FilenamePrefix` property in `Resources\Satellites.json` to disambiguate satellites. For satellites which share filenames, such as Elektro-L No.2 and Elektro-L No.3, 
a disambiguation file can be specified in order for Sanchez to uniquely identify satellites.

# Usage

A sample image paths file is provided in the `Resources` folder:

```json
[
  {
    "Satellite": "Electro-L N2",
    "Directory": "c:/satellite/electro-l-n2"
  },
  {
    "Satellite": "Electro-L N3",
    "Directory": "c:/satellite/electro-l-n3"
  }
]
```

Either modify this file or create a copy, updating the `Directory` properties as appropriate. The `Satellite` key should match `DisplayName` in the `Resources\Satellites.json` file. Only
source images which require disambiguation require population in this file. If you are rendering a mixture of satellites, regular filename matching will apply to satellites not present 
in the file.

Once a file is prepared, specify its path as the  `-p / --imagepaths` argument. Note that once this file has been specified, images will be ignored for satellites in the file and _not_
in the specified directories.
