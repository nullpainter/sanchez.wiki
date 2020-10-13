PNG overlays can be applied to single geostationary and equirectangular projection, using the `-O / --overlay` argument. It is assumed that the overlay file has transparency, otherwise the final image will be fully masked.

**Note that this feature will be removed in the next version, replaced by configurable CLUT (colour look-up table) support for all modes.**

## Limitations

Overlays are supported for non-stitched rendering only.

Overlays are technically supported for batch rendering, however only a single overlay image can be provided so this use case is suited only for rendering of static text or images.

<img src="images/overlay/overlay-thumbs.jpg" alt="Overlay samples"/></a>

## Sample usage

### Equirectangular projection

`sanchez reproject -o output.jpg -s IMG_FD_020_IR105_20200907_032006.jpg -O overlays\IMG_FD_020_IR105_20200907_032006_ENHANCED.png`

### Geostationary projection

`sanchez -o output.jpg -s IMG_FD_020_IR105_20200907_032006.jpg -O overlays\IMG_FD_020_IR105_20200907_032006_ENHANCED.png`