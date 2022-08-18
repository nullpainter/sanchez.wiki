Custom full colour underlay images can be used with Sanchez via `-u / --underlay`, specifying the path to the target image.

Three equirectangular underlays from the [NASA Visible Earth](https://visibleearth.nasa.gov/collection/1484/blue-marble) collection are included with Sanchez:

* 1km spatial resolution daytime
* 2km spatial resolution daytime
* 1km spatial resolution nighttime

This section details alternative underlays which may be used with Sanchez, or with companion tools.

## Alternate underlays

Alternate underlays are published to a separate [Sanchez underlays](https://github.com/nullpainter/sanchez-underlays) repository.


# XPlanet day/night

The day and night underlays bundled with Sanchez can be used by [Xplanet](http://xplanet.sourceforge.net/) to create composite day/night images. The underlays below were created by [mlavespere](https://github.com/mlavespere) to add better contrast between day and night.

To use, you will need to update your Xplanet configuration to use the night underlay, and replace the replace the `earth.jpg` and `night.jpg` in `xplanet/images` with the images below.

Note that Sanchez currently performs 2D blending of the underlay and satellite images and is therefore unable to accurately adjust the IR image for nighttime images. For full control, it is recommended that an [equirectangular](Reprojection-modes) render is first created in Sanchez, and XPlanet used to create the 3D render, using this as the image map.

## Sample output

<a href="images/sample-images/day-night.jpg">
<img src="images/sample-images/thumbs/day-night.jpg" title="Day/night underlay" width="40%" /> 
</a>


## Xplanet configuration

Edit `xplanet/config/default` and add the following line to the `[earth]` section:

```
night_map=night.jpg
```

## Xplanet sample usage

```
xplanet -body earth -projection rectangular -num_times 1 -geometry 10848x5424 -output underlay.jpg
```
If desired, a timestamp may be specified using `-date YYYYMMDD.HHMMSS`. See the Xplanet [README](http://xplanet.sourceforge.net/README) for more details.

This combined day/night output underlay image may then be used by Sanchez using the `-u / --underlay` argument.


