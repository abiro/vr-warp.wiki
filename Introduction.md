## Introduction

To produce a sense of immersion, virtual reality applications need to render different images for both eyes simultaneously. This poses a major challenge, as it significantly increases the computational resources required for rendering. While  optimization techniques exist to avoid having to duplicate the entire procedure, performance remains an issue. This is especially true in web browsers and on mobile devices, where, due to to the constraints of the available graphics API, there is less room for optimization, yet performance is an even more pressing concern.

One way to overcome this issue is to apply a relatively cheap transformation to the image rendered for one eye based on the depth buffer to produce the image for the other eye. The application of this transformation to VR-rendering (usually referred to as 3D warping or reprojection) has been the subject of some interesting, but rather limited research. The use of this technique is currently discouraged in the VR-community, but I have yet to find hard information as to why. The following issues are generally thought to be its shortcomings:

1. Disocclusion artifacts are liable to occur.
2. The view near screen edges in the target image is missing from the source image.
3. Inability to handle transparent objects,
4. specular surfaces,
5. and the diffuse shading of curved surfaces.

At first glance, none of these issues seem to be unsolvable. The information missing where a disocclusion artifact occurs is available, just not in the image being warped. An obvious solution to explore is to alternate source eyes and fill the holes in a warped image from the previous, unwarped, render. To overcome the second issue, images could be simply rendered with a larger field of view. The supposed problem with transparent objects is that they are missing from the depth buffer which is used in the warp. If this is a problem at all, it can be solved by rendering transparent objects for both eyes in a separate pass. Since this is how transparent objects are rendered usually anyway, this is not a setback. The fourth and fifth issues need some experimentation to be better understood, however seeing how closely the two viewpoints are located, and the fact that using visual effects that differ between eyes is considered bad practice, these issues do not seem to be insurmountable either.

A different challenge comes from the implementation of 3D warping in that it must be must a backward mapping procedure to work fast. This is not an easy feat given the length of the epipolar line for objects close to the camera. The most promising solution proposed so far in the literature is fixed-point iteration, but it is possible that a more efficient procedure can be found (e.g. by taking a predictive approach).

Given the potential performance gains, I believe that a thorough exploration of the topic is warranted. While it may not be possible to find a solution that works in general, it would be nevertheless beneficial to gain a better understanding of 3D warping for speeding up VR-rendering under different circumstances. Therefore, the goal of this project is to explore the problem by producing demos for various scenes and to develop a generic solution if possible. The code developed over the course of this project targets WebVR, but the results should be applicable on other platforms as well.

As a first step, I present a demo for the trivial case of a stationary camera with objects relatively far away. The purpose of this demo is to provide an initial implementation for 3D warping. The demo is not compatible with VR-devices, it simply renders two images side-by-side to the window buffer. It is still work in progress, as the warping procedure suffers from several [issues](). For the steps after fixing these, see the [road map.]()

I am looking for collaborators to produce demos for test cases. Feedback is encouraged by opening an issue or by e-mail.