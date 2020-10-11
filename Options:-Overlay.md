Image overlays can be applied to single geostationary and equirectangular projection, using the `-O / --overlay` argument. Note that overlays aren't yet supported for stitching or virtual satellite rendering.

Overlays are technically supported for batch rendering, however only a single overlay image is currently supported so this use case is suited only for rendering of static text.

<img src="images/overlay/overlay-thumbs.jpg" alt="Overlay samples"/></a>

## Sample usage

### Equirectangular projection

`sanchez reproject -o output.jpg -s IMG_FD_020_IR105_20200907_032006.jpg -O overlays\IMG_FD_020_IR105_20200907_032006_ENHANCED.png`

### Geostationary projection

`sanchez -o output.jpg -s IMG_FD_020_IR105_20200907_032006.jpg -O overlays\IMG_FD_020_IR105_20200907_032006_ENHANCED.png`