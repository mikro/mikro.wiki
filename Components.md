Mikro exposes a few crucial components at its top level.

## Events
The event stream is meant to be used as a way for services to communicate between each other. Use this for example to let another service know, that a transaction state has changed and should be worked on. This is preferred to the current service calling another services endpoint as this introduces state and a point of failure.

You can choose between using a Redis or Kafka back end for the PubSub at the moment, but we intend to add MQTT soon. Mikro is also keeping a Redis connection for internal use so its recommended to use Redis for events as well to reduce infrastructure overhead.

### API

**publish**   
Sends a new event in the stream

```typescript
type publish = (eventName: string, data: IEventData) => void

mikro.publish("hello", {data: "world"})
```

**subscribe**  
Subscribes to an event

```typescript
type subscribe = (eventName: string, callback: IEventCallback) => void

mikro.subscribe("hello", (err, message) => {
  console.log(message.data)   //world
})
```

## Configuration
The configuration is a simple object property that is managed by the framework and should not be directly accessed. It is automatically held up to date. Configuration changes can be made by everyone with access to the internal Redis service. For more on that [see here](#missing).  

### API

**config**  
Gets the configuration on the given key. This will only return a string-type object at the moment and will return a provided default value if the key has not been set. This can be overloaded with an expected return type. If conversion fails, an error will be returned.
```typescript
type config = (key: string, default: any) => string
type config = (key: string, default: any, casting: any) => typeof casting | error

mikro.config("name", "jörg") //returns value or "jörg"
mikro.config("update", true, boolean) //tries to cast value to boolean
```