# No files being processed

If Sanchez isn't producing any output, check:

1. The file naming matches the expected naming in the `Resources/Satellites.json` file.
2. If stitching images, the file timestamp matches the expected timestamp format. See [Satellite identification](Satellite-identification) for details.
3. The output file doesn't already exist. If you wish to override it, use `-f`
4. Verbose output via `-v`, or by looking in the `logs` directory
