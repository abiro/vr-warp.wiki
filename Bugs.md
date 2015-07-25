### Bugs

1. Breaks at edges.
2. Breaks close to x = 0.
3. Off by one at screen coord values 0, 0.5, 0.75
4. Breaks if framebuffer is not square with power of 2 side length.
5. Disocclusions are not handled.
6. Needs better reconstruction. Current implementation amounts to box filter.