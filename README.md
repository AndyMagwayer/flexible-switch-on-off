# flexible-switch-on-off

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## Fast clicks versus settled state

The inline handler flips `on` immediately, then adds `animate` and schedules its removal after 300 ms. It does not cancel an earlier timer. When testing quick repeated clicks, distinguish the final on/off state from the short animation: an earlier timeout can remove the animation class during a later transition.
