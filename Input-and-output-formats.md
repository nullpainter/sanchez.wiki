Sanchez accepts a path to input file(s) via `-s / --source` and output file(s) via `-o / --output`. The nature of these values depends on the mode in which Sanchez is being used.

Input files can either be to a directory, a single file, or a glob pattern (e.g., `images\**\GOES*.jpg`)

| Source type         | Options | Output type | Output
|---------------------|---------|-------------| --------------------------------------------------------------------------------------------------
| **Single source**   |         | File        | Satellite image composed with full-colour underlay
| **Multiple source** |         | Directory   | A single composed image is created per source file, with filenames based on the source filenames
| **Multiple source** | Target longitude, timestamp   | File | A single composed image is created based on a virtual satellite at a target longitude. Source images are expected contain images from multiple satellites. See [Reprojection](Options%3A-Reprojection) for details.

## Reprojection

The following are based on using Sanchez in the `reproject` mode.

| Source type         | Options | Output type | Output
|---------------------|---------|-------------| --------------------------------------------------------------------------------------------------
| **Single source**   |         | File        | Satellite image composed with full-colour underlay, reprojected
| **Multiple source** |         | Directory   | A single composed and reporojected image is created per source file, with filenames based on the source filenames
| **Multiple source** | Timestamp   | File | A single composed, reprojected and blended image is created. Source images are expected contain images from multiple satellites. See [Reprojection](Options%3A-Reprojection) for details.
| **Multiple source** | Interval, timestamp   | Directory | Multiple time-lapsed composed, reprojected and blended images are created. Source images are expected contain images from multiple satellites. See [Reprojection](Options%3A-Reprojection) for details.

