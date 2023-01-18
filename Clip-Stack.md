Scissoring can be used to limit rendering to a specific area of the screen. This is implemented by the `ClipStack` class.

## Instancing
While you **can** instantiate ClipStack, it is generally not recommended, unless you have a lot of experience and know what you're doing. Use `ClipStack.globalInstance` instead, if you just need access to an instance of ClipStack.

## Defining a new scissor area
To add a new scissor window, use `clipStack.addWindow(matrixStack, new Rectangle(fromX, fromY, toX, toY));`. This will automatically transform the provided area with matrixStack, as to not break when transforms are applied.

## Removing a scissor area
To remove a previously added scissor window, use `clipStack.popWindow();`. If you don't want to watch out for possible window remains, use `clipStack.use(matrixStack, rectangle, runnable);` instead, which will automatically make a new window specified with `matrixStack` and `rectangle`, run your render code in `runnable`, and pop the previously added window off the stack again.