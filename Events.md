Events are used by the library to broadcast certain things happening. Currently, only 2 events are broadcasted: `RenderEvent.World` and `.Hud`.

## Listening for events
To make a new event listener, make a new class for your events, a new method in said class that accepts one parameter, that being the event it wants to listen to. Annotate that method with `@MessageSubscription`. Then, to register the event handler, call `Events.manager.registerSubscribers(new EventHandler());`

### Example
```java
class EventHandler {
    @MessageSubscription
    void onHud(RenderEvent.Hud hudEvent) {}
}
// in your mod main:
Events.manager.registerSubscribers(new EventHandler());
```

## Unregistering from events
To unregister your handler class from the event system, use `Events.manager.unregister(EventHandler.class);`