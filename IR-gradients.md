When applying [IR colour enhancement](IR-colour-enhancement) using the `-c / --clut` option, a JSON gradient file is read and mapped to IR pixel intensity.

# Included gradients

The following gradient definitions are included in Sanchez. If you have a gradient that you think is worthy of inclusion, [let me know!](https://github.com/nullpainter/sanchez/issues)!

## Red/blue

This is the default gradient if none is specified via `-g / --gradient`. It's defined in `Resources/Gradients/red-blue.json`:

<img src="images/gradients/gradient-blue-red.png" alt="Blue/red gradient" style="border-radius:5px; width:100px"/>


## Purple/yellow

Alternative gradient, defined in `Resources/Gradients/purple-yellow.json`:

<img src="images/gradients/gradient-purple-yellow.png" alt="Purple/yelow gradient" style="border-radius:5px"/>

# Custom gradients

Gradient files contain a list of RGB tuples and positions ranging from 0.0 - 1.0. Each gradient file should ideally have at least two colours - one at position 0.0 and one colour at position 1.0.

Colours are interpolated using CIE L*C*h for aesthetically pleasing results, so only key colours are required to be included.

Example gradient file structure:

```
[
  {
    "Colour": "420157",
    "Position": 0.0
  },
  {
    "Colour": "#46317e",
    "Position": 0.1428
  },
  {
    "Colour": "#38598e",
    "Position": 0.2857
  },
  {
    "Colour": "#28798e",
    "Position": 0.4286
  },
  {
    "Colour": "#1d9788",
    "Position": 0.5713
  },
  {
    "Colour": "#38b977",
    "Position": 0.7143
  },
  {
    "Colour": "#7fd14f",
    "Position": 0.8571
  },
  {
    "Position": 1.0,
    "Colour": "#fae623"
  }
]
```

# Resources

* [Color Brewer](https://colorbrewer2.org/#type=sequential&scheme=YlGnBu&n=8) is a great source for gradients
* [Colorpicker for data](http://tristen.ca/hcl-picker/#/hlc/6/1/15534C/E2E062) is another excellent resource for custom gradients