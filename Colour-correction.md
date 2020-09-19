# Tinting

A colour tint is applied to satellite imagery in order to avoid clouds appearing grey. The default tint is `#1b3f66`, but any RGBA value can be used. 

Tint is applied using the `-t / --tint` argument, with or without the leading `#`.

Examples, using `#244456`, `#0e3b66`, and `#03517d`, respectively:

<a href="/nullpainter/sanchez/blob/master/Documentation/tint/244456.jpg"><img src="/nullpainter/sanchez/blob/master/Documentation/tint/thumbs/244456.jpg" alt="#244456"/></a>
<a href="/nullpainter/sanchez/blob/master/Documentation/tint/0e3b66.jpg"><img src="/nullpainter/sanchez/blob/master/Documentation/tint/thumbs/0e3b66.jpg" alt="#0e3b66"/></a>
<a href="/nullpainter/sanchez/blob/master/Documentation/tint/03517d.jpg"><img src="/nullpainter/sanchez/blob/master/Documentation/tint/thumbs/03517d.jpg" alt="#03517d"/></a>

## Sample usage

```
sanchez -o output\geostationary -s sample-images -t 244456
```

# Colour correction

Brightness and saturation can be applied to the final image using `-b / --brightness` and `-S / --saturation`. Both can nominally be set to values from `0.0` to `1.0`, however values over `1.0` can be specified with possible loss of detail.

## Sample usage

```
sanchez -o output -s sample-images -S 1.0 -b 1.2
```
