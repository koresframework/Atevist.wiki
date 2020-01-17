Welcome to the EventSysd, the event distributor.

## Event distribution
EventSysd is a distributor of events, it sends events to connected clients in distributed stateless platforms, such as microservices platforms.

## EventSysd
EventSysd is designed to provide intercommunication between services without relying on a centralized server or services and doing that in a high scalable way.

## EventSysd vs Message queues
EventSysd is an _event based platform_, everything is written on top of events, in other hand, Message queues (or Message Brokers), are _message based_. The key difference between both concepts is that **Events** _describes what happened_ or _what is happening_, and **Messages** are a form of communicating everything, even Events could be communicated between messages.

So, looking at that, EventSysd are more specific for systems that want to communicate events that happens in their platform, such as changes and events that needs to be propagated like: user updates, publications, and so on.

Also, EventSysd could be used to propagated events that does not need to be immediately propagated, for example, changing cloud machine hardware specification, this is an operation that is already expected to take sometime before really having effect, so, this is a low priority event.

**TODO**
