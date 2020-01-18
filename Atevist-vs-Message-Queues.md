**Atevist** is an _event based platform_, everything is written on top of events, in other hand, Message queues (or Message Brokers), are _message based_. The key difference between both concepts is that **Events** _describes what happened_ or _what is happening_, and **Messages** are a form of communicating everything, even Events could be communicated through messages.

So, looking at that, **Atevist** are more specific for systems that want to communicate events that happens in their platform, such as changes, interactions, and events that needs to be propagated between services like: user updates, publications, and so on.

Also, **Atevist** could be used to propagated events that does not need to be immediately propagated, for example, changing cloud machine hardware specification, this is an operation that is already expected to take sometime before really having effect, so, this is a low priority event.

### Channels vs Queues

**Atevist** uses a concept called _Channels_, in other hand, **Messages queues** uses _Queue_ concept, which you bind queues to exchanges, and the messages are sent to _Queues_ and then consumed, following these concepts, you could have various _Queues_ which messages are pushed into and then consumers pull these messages from queues. In **Atevist**, channels are way to listeners (like addresses), and listeners are "passive", rather than "active", like consumers are.

In **Atevist** there is no concept of individual queues, events are broadcasted to everyone which listen to their channels.

### Is Atevist a Broker?

You could find a more explained version in [FAQ](https://github.com/koresframework/Atevist/wiki/FAQ), but yes and no. Atevist could be used as a Broker or in Brokerless communication.

## Choosing between Atevist and Message Queues

This is a decision that you should made, do you need a complex messaging system, or an event oriented communication?