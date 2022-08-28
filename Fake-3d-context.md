A fake 3d context is a fake 3d scene, which can be used to draw RenderActions in 3d, while staying on the hud.

# Creating a 3d context
To create a 3d context, just make a new `CameraContext3D.Builder` and configure the camera.

# Using a 3d camera
To use the created camera, call `CameraContext3D#use(Runnable);`, with the runnable being the rendering calls (in 3d space). Make sure to pass the 3d camera into the RenderActions.

The 3d camera also has some extra methods for manipulating the look direction, the javadoc explains everything.