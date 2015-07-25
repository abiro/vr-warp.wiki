#### Next steps:

1. Fix bugs.
2. Implement eye-flipping.
3. Implement fixed-point iteration to search the epipolar line to allow for closer objects.
4. Make VR-friendly scene with view point translation and implement for VR.
5. Explore other options for backward mapping reprojection.

#### Beyond:

1. Develop a stackgl module for generic scenes with a THREE.js wrapper.
2. Create a test suite that allows developers compare the frames produced by their current method and the warping method.
3. Create VR-ready demos for more advanced test cases and refine the method based on these and developer feedback:

- large disocclusions
- anti-aliasing
- specular surfaces
- shadows, specular highlights, caustics
- reflections, refractions (esp. water)
- skyboxes, billboards, bump mapping
- transparent surfaces
- translucent surfaces (fog, fire, smoke, etc.)
- various lighting techniques (point, directional, area, environmental)
- fast, moving objects in the scene
- motion blur
- UIs, visible parts of the avatar

Suggestions are welcome by opening an issue.