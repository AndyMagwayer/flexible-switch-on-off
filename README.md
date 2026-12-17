# flexible-switch-on-off

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## Keyboard behavior differs between the controls

The radius slider is a native input. The power control is an inline click handler on `.in-out-container`, a `div`, not a button. If reusing the component, give the power control an actual keyboard-operable button with an announced state; the fact that the nearby slider works with arrow keys does not make the power control accessible.
