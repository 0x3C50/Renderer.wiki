A render action is a wrapper for rendering a BufferBuilder, with extra utilities.
# Obtaining
Every 3d render call will return a RenderAction. You can also make your own by making a new instance with the BuiltBuffer and preffered shader for rendering.
# Using
To render a RenderAction once, call `RenderAction#drawWithoutVBO(MatrixStack);`, where matrixStack is the context MatrixStack. Note that this will not create any new VBOs, but use a reusable one.
## Using multiple times
If you have a large RenderAction and would like to cache it, call `RenderAction#drawWithVbo(MatrixStack)`. This will create a new VBO, upload the buffer to it and draw from the vbo from there on, to not have to regenerate the buffer each time. To destroy the vbo, call `.delete()`.