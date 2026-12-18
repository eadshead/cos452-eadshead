# Ethan Adshead COS 452 Capstone
This is demonstration of the techniques we have
developed during the COS 452 computer graphics course using the WebGL API. 

## Video Presentation

[Click Here For My Video Presentation](https://youtu.be/wPtauVSXrRs)

## The scene

My scene depicts a 3D mesh character created from 9 cubes standing in a field adjacent to the woods. The character has the ability to walk around side to side using the A and D keys as well as jump with the space key. They can also rotate around using the mouse. They rotate 360 degrees around the y axis and 90 degrees around the x axis. The scene can be zoomed in or out of.

## Techniques used

Regarding the techniques I used from the course, I have mixed 2D and 3D textures using the techniques we have learned during week 9 with UV mapping. I created pixel art images using the GIMP program to act as my textures. The textures for each face of the 3D mesh are just sourced from one UV map image I created. Each face is from one section of the image. The 2D textures for the background and foreground are also created this way but they use the whole image each instead of sections. For the 3D model vertices, I used techniques learned from week 8. I designed 52 unique vertices that would make up the mesh of 41 faces. In the end this accounted for 246 total vertices drawn for the 3D mesh when counting duplicates. The ability to interact and animate the character and the scene was influenced by the work we did in week 12 with event listeners. The use of uniforms for this was introduced in week 4. This was particularly useful for transforming the mesh and scaling the background and foreground for the animation. The week 6 work also helped introduce the use of using transformation matrices to the project. This was necessary to rotate, translate and scale the character. The final thing that was crucial to getting the scene to work at all was the introduction of blending and using the alpha color channel in week 13. Only the foreground would be visible if not for this since it relies on transparency to show the background and 3D mesh.

## Reflection

There was definitely compromise to what I wanted to achieve with this scene. The pixel art took a while to create so it wasn't viable to always redo it if I wanted to change the scene drastically. This was pertinent for zooming because you need more image to account for zooming out further. It was because of this that I limited the amount you could zoom in or out. I would've also liked to have the zoom locked to the player's position. Another feature that I tried to get to work well is having the player wrap around to the other side of the scene when they walk out from one. This works fine if you have one zoom level for the scene or the width of the scene never changes. It breaks because you wrap around too early when zoomed out and too late when zoomed in. In the end I had to choose which feature I liked better and zooming won out. For similar reasons I discarded the idea that the edges of the scene should act as a wall. The flow of logic with the character's translations made it so that it was difficult to implement these. Another thing I would have also liked to implement is independent rotation of the head on the body of my character. While I think the pixel art does its job, I think it definitely has room for improvement. Overall though, despite the many things I have mentioned, I think the scene feels immersive and my comprises were fair.