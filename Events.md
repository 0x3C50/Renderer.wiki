The renderer library emits events for various things happening in the game.

# Event types
- An entity being rendered (`ENTITY_RENDER`)
- A block entity being rendered (`BLOCK_ENTITY_RENDER`)
- A block being rendered <sup>[note 1](#note-1)</sup> (`BLOCK_RENDER`)
- The hud being rendered <sup>[note 2](#note-2)</sup> (`HUD_RENDER`)
- The world being rendered (`WORLD_RENDER`)
- A screen being rendered <sup>[note 3](#note-3)</sup> (`SCREEN_RENDER`)
## Quirks

### Note 1
Block rendering in minecraft is a bit different than, for example, entity rendering, minecraft renders the blocks when they need to be updated, then caches them inside of a VBO for each chunk. This means, that the BLOCK_RENDER event will only be emitted for every block that needs to be updated, when it needs to be updated. **NOT** every frame.

### Note 2
The hud render event is only emitted when the F1 key is not toggled.

### Note 3
The screen render event is only emitted when a screen is present, and no overlay is.

# Registering event handlers
To register an event handler, you need to have a method ready for handling the event, and a registerer. Example:

`EventHandler.java`
```java
@EventListener(EventType.BLOCK_ENTITY_RENDER)
void blockEntityRendered(BlockEntityRenderEvent event) {
    // use event here
}
```

`ModMain.java`
```java
@Override
public void onInitializeClient() {
    Events.registerEventHandlerClass(new EventHandler());
}
```

This will register your event handler class `EventHandler` as event handler, and add each event method annotated with `@EventListener` to the event queue.

# Event shifts
An event has 2 different shifts: `PRE` and `POST`.
## PRE
The PRE shift is emitted **before** an event happens. Here you can cancel the event if you wish to.

## POST
The POST shift is emitted **after** or **when** an event happens. Here you can, for example, render your own content.

Cancelling the event here won't do anything, but will not throw an exception either.