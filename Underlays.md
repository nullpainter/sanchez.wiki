Two equirectangular underlays from the [NASA Visible Earth](https://visibleearth.nasa.gov/collection/1484/blue-marble) collection are included with Sanchez; one daytime underlay, and one nighttime underlay.

This section contains alternative underlays which may be used with Sanchez, or with companion tools.

# XPlanet

The day and night underlays bundled with Sanchez can be used by XPlanet to create composite day/night images. The underlays below are created by [mlavespere](https://github.com/mlavespere) to add better contrast between day and night.

To use, replace the `earth.jpg` and `night.jpg` in `/usr/share/xplanet/images` with the images below and run:

```
xplanet -body earth -projection rectangular -num_times 1 -geometry 10848x5424 -output underlay.jpg
```

This combined day/night output underlay image may then be used by Sanchez using the `-u / --underlay` argument.

<a href="images/underlays/xplanet/day.jpg"><img src="images/underlays/xplanet/thumbs/day.jpg" alt="day"/></a>
<a href="images/underlays/xplanet/night.jpg"><img src="images/underlays/xplanet/thumbs/night.jpg" alt="day"/></a>
