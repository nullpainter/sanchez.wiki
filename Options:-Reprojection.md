TODO document autostitching, nounderlay, tolerance.

## Sample usage

### No stitching

With the no-stitch mode, images in the source directory are reprojected and saved individually in the output directory.

```
sanchez\sanchez reproject -o output -s sample-images -a
```

### Stitching

When stitching, a target timestamp must be provided. Images in the source directory are scanned and a single image per satellite with the closest timestamp is utilised.

```
sanchez reproject -o output\stitched.jpg -s sample-images --mode stitch -T 2020-08-30T03:50:20 -a
```

### No underlay

When rendering a single image with no underlay and a .png output file is specified, the image is rendered on a transparent background.

![Image with transparent background](images/sample-images/transparency.jpg)