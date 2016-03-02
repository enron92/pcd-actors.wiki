# Documentation

An UML class diagram that describes project design and architecture is shown
below.

![Class diagram](https://db.tt/g4Msjl1Y)

The project was a sort of _test-driven development_ exercise. `ActorSystemImpl`
is a fake _Singleton_—with public constructor—because of tests.

Mailbox stores messages in a generic data structure named `ImmutablePair`, in
order to permanently link a message with its sender.

`ActorCore` implements `Runnable` interface and it is submitted to
`ActorSystemImpl`'s `ExecutorService` that manages concurrency between actors'
execution threads.