# flexible-switch-on-off

## Keep visual noise out of a cropped embed

The opening SVG in [index.html](index.html) is a low-opacity noise overlay using `url(#noiseFilter)`. It is separate from the nested switch shapes. If reusing just the control, keep the overlay and filter together or omit the overlay; the slider radius is driven separately by [index.js](index.js).
