In `reproject` mode, Sanchez reprojects geostationary IR images into plate carrée projection. This mode allows:

* Individual image reprojection
* Multiple satellite stitching
* Timelapse stitching

See [Reprojection](Options%3A-Reprojection) for options.

## Sample usage

### No stitching

With the no-stitch mode, images in the source directory are reprojected and saved individually in the output directory.

```
sanchez\sanchez reproject -o output -s sample-images -a
```

### Stitching

When stitching, a target timestamp must be provided. Images in the source directory are scanned and a single image per satellite with the closest timestamp is utilised. 

```
sanchez reproject -o output\stitched.jpg -s sample-images -T 2020-08-30T03:50:20 -a
```

#### Time tolerance

Give a target timestamp, Sanchez identifies images which are either captured at or near the timestamp. The maximum time tolerance for determining whether an image is included is defined by `-d` / `--tolerance` and is specified in minutes. If no tolerance is provided, the default of 30 minutes is used.

#### Required satellite count

Of particular use when producing a timelapse, the minimum number number of required satellites can be specified via `-m` / `--minsatellites`. When this is set, only images are produced which contain at least the specified number of satellites.


### Stitched timelapse

To create a stitched timelapse, use the `-I` / `--interval` option to specify the interval in minutes between frames. The interval must be less than or equal to the tolerance. If a timestamp isn't specified with `-T`, all images in the source folder are targeted. An optional end timestamp may be specified with `-e` / `--endtimestamp`.

```
sanchez reproject -o output\stitched -s sample-images -I 60 -a
```

And with end timestamp:

```
sanchez reproject -o output\stitched -s sample-images -T 2020-08-30T03:50:20 -e 2020-09-30T00:00:20 -a
```
