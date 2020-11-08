Geostationary rendering - i.e., not providing the `reproject` mode - allows for custom haze to be added to the image. This is a subtle effect which simulates atmosphere and can give a bit more depth to the image.

Haze is added via the `-h / --haze` command-line argument, and can be between `0.0` and `1.0`. 

To adjust the haze opacity, use the `-O / --hazeopacity` argument. This also has a range between `0.0` (transparent) and `1.0` (opaque).

Examples, with no haze and maximum haze:

<a href="images/haze/no-haze.jpg"><img src="images/haze/thumbs/no-haze.jpg" alt="No haze" title="No haze"/></a>
<a href="images/haze/max-haze.jpg"><img src="images/haze/thumbs/max-haze.jpg" alt="No haze" title="Maximum haze"/></a>

## Sample usage

`sanchez -o output -s sample-images -h 1.0`