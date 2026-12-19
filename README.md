# flexible-switch-on-off

## Resize the three nested shapes together

[main.css](main.css) sizes the outer shape with `--object-size` and computes the two inner widths as `0.79` and `0.58` times that size. For a compact version, adjust the shared dimension instead of overriding only the outer width; otherwise the inner shapes stop tracking the surrounding frame.
