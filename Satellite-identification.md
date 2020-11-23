# Filename matching

Sanchez matches satellite imagery to known satellites based on optional file prefix, optional file suffix, and, when stitching satellite images, by filename timestamp.

File prefixes are registered in `Resources\Satellites.json`. If you have changed the default file prefix, you will need to edit the appropriate satellite definition.

When stitching images, Sanchez needs to identify the closest satellite imagery based on the provided timestamp. This matching is performed by regular expressions in code. Currently, default filenames created by `goesproc` and `xrit-rx` are supported.

# Custom satellite support

Sanchez normalises geostationary satellite imagery to be consistent with images received via GOES-R satellites. It is therefore technically possible for Sanchez to process images from any satellite, provided a suitable section is added to the `Resources\Satellites.json` file.

## Cropping

Because the Himawari-8, GK-2A and Electro images have a border around the disc that the GOES-16 and GOES-17 images lack, a `Crop` section is present. This specifies the ratio of pixels to be cropped for top, right, bottom and left edges respectively.

For example, a crop value of `0.007273` for an image of 2200px will result in a crop of 16px. Typically, all four crop values will be the same, but they may be different if a horizontal or vertical offset is required.

## Filename prefix / suffix

The `FilenamePrefix` and/or `FilenameSuffix` properties may be populated to disambiguate satellites. Both accept regular expressions.

## IR inversion

If the source IR image is inverted, set the `Invert` property to `true`.
