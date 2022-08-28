The renderer library provides easy access to font rendering.

# Performance issues
The TTFFontRenderer implementation isn't the most performant, but does its job well enough if you know what you're doing.

# Example
See [Registering event handlers](https://github.com/0x3C50/Renderer/wiki/Events#registering-event-handlers) before doing this.

`EventHandler.java`
```java
TTFFontRenderer fontRenderer;
@EventListener(EventType.HUD_RENDER)
void hudRendered(RenderEvent event) {
    //                                                                       Font name        Font mode   Font size
    if (fontRenderer == null) fontRenderer = TTFFontRenderer.create(new Font(Font.SANS_SERIF, Font.PLAIN, 9)); // Lazy init
    fontRenderer.drawString(Renderer3d.getEmptyMatrixStack(), "Hello world", 10, 10, Color.WHITE);
}
```

The font renderer is lazily initialized, because the opengl context needed for it might not be present when the class is initialized.

The javadoc on the TTFFontRenderer class explains everything else.

# Quirks
Since the font renderer generates a lot of textures, make sure to cache each renderer for later use.