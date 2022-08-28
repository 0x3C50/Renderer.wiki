Among the 3 extra framebuffers the renderer library introduces, is the `BlurMaskFramebuffer`. It allows you to write a mask to it, then use that mask to blur content behind the framebuffer.

# Usage
## Drawing
To draw to the framebuffer, call `BlurMaskFramebuffer.use(Runnable);`, with the runnable being render calls to draw to the mask. The color of the elements you're drawing does not matter, but the alpha does.
## Rendering
To render the mask made in the previous step, call `BlurMaskFramebuffer.draw(float);`, with the float being the radius of the blur at full alpha. This radius is multiplied by the alpha from the mask to determine how much blur to apply.

| Alpha      | Blur radius multiplier |
|------------|------------------------|
| 255 (100%) | 1 (Full blur)          |
| 100 (40%)  | 0.4 (~Half blur)       |
| 0 (0%)     | 0 (No blur, default)   |

# Example
See [Registering event handlers](https://github.com/0x3C50/Renderer/wiki/Events#registering-event-handlers) before doing this.
`EventHandler.java`
```java
@EventListener(EventType.HUD_RENDER)
void hudRendered(RenderEvent event) {
    BlurMaskFramebuffer.useAndDraw(() -> {
        //                                                                     X    Y    Radius Samples
        Renderer2d.renderCircle(Renderer3d.getEmptyMatrixStack(), Color.WHITE, 100, 100, 20,    40);
    // Blur radius
    }, 16);
}
```
![image](https://user-images.githubusercontent.com/99053360/187074271-0392fff5-485c-4acd-bcd2-5b454a182ce3.png)
