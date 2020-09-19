Geostationary rendering - i.e., not providing the `reproject` mode - allows for custom haze to be added to the image. This is a subtle effect which simulates atmosphere and can give a bit more depth to the image.

Haze is added via the `-h / --haze` command-line argument, and can be between `0.0` and `1.0`. 

Examples, with no haze and maximum haze:

<a href="/nullpainter/sanchez/raw/master/Documentation/haze/no-haze.jpg"><img src="/nullpainter/sanchez/raw/master/Documentation/haze/thumbs/no-haze.jpg" alt="No haze" title="No haze"/></a>
<a href="/nullpainter/sanchez/raw/master/Documentation/haze/max-haze.jpg"><img src="/nullpainter/sanchez/raw/master/Documentation/haze/thumbs/max-haze.jpg" alt="No haze" title="Maximum haze"/></a>

## Sample usage

`sanchez\sanchez -o output -s sample-images -h 1.0`