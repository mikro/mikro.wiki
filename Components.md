Mikro exposes a few crucial components at its top level.

## Events
The event stream is meant to be used as a way for nodes to communicate between each other. Use this for example to let another service know, that a transaction state has changed and should be worked on. This is preferred to the current service calling another services endpoint as this introduces state and a point of failure.
You can choose between using a Redis or Kafka back end for the PubSub at the moment, but we intend to add MQTT soon. Mikro is also keeping a Redis connection for internal use so its recommended to use Redis for events as well to reduce infrastructure overhead.

## Configuration