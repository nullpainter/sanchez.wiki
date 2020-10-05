When a timestamp is specified (`-t` / `--timestamp`) along with a target longitude (`-l` / `--longitude`), Sanchez will perform a [multiple satellite stitch](Options%3A-Reprojection-modes#stitching) and reproject the image back to a geostationary image, simulating a satellite at a given longitude.

This allows for virtual satellite images to be created, comprised of more than one source image.