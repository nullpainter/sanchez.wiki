Sanchez pre-1.0 required an explicit underlay image and optional mask to be provided. These are no longer necessary - Sanchez dynamically generates the mask and underlay based on the identified satellite.

This matching is performed by file prefix. If you have changed the file prefix from the standard, edit `Resources\satellite.json` to suit.