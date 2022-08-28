A clipping rectangle stack for scissoring
# Usage
## Adding a window
To add a window, call `ClipStack#addWindow(MatrixStack, Rectangle);`, where matrixStack is the MatrixStack used to transform the Rectangle, and rectangle are the bounds for the window. Everything rendered beyond adding the window will only be rendered if it conforms to it.
## Removing a window
To remove the last added window, call `ClipStack#popWindow();`. This will pop the last window from the stack.
## Ignoring the stack
To render something outside of the stack without it being clipped off, call `ClipStack#renderOutsideClipStack(Runnable);`, where runnable are the rendering calls to be executed outside of the clip stack.

# Instancing
While you can make a new instance of a ClipStack, a global instance is available at `ClipStack.globalInstance`.