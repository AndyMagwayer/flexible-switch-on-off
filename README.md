# Flexible on/off switch

Open [index.html](index.html) with [main.css](main.css) and [index.js](index.js) beside it.

## Keep the radius slider identifiable

The native `#slider` has `min=0`, `max=50`, and `value=50`, but the markup has no associated label or accessible name. The script updates the shared `--radius` property of `.out-container`; the slider changes the shape, not the on/off state. When integrating this demo, associate an explicit label such as **Corner radius (%)** with the slider, and verify that the browser accessibility inspector announces its name and value independently of the central switch.
