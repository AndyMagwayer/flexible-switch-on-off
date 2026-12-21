# flexible-switch-on-off

Browser prototype. Open [index.html](index.html) to inspect the demo.

## Edit the glow without changing the switch geometry

The green lit state in [main.css](main.css) is split across two rules: `.in-out-container.on svg` changes the icon fill, while the matching `svg > *` rule changes the drop shadow. Update both colors for a theme change; the click handler in [index.html](index.html) only toggles the state class.
