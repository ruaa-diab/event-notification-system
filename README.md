# Event notification system

A publish and subscribe system in plain Java, with no framework. I wrote it during my internship at Exalt Technologies to practice design patterns on something that actually runs.

An admin creates a task, or a scheduler produces reminders and heartbeats. Subscribers only hear about the events they asked for.

```mermaid
flowchart LR
  A[Admin<br/>new task] --> P[ManagingSubscribers<br/>publish]
  S[Scheduler<br/>reminders, heartbeats] --> P
  P --> H[EventHistory]
  P --> F{Do the subscriber's<br/>filters match?}
  F -->|yes| N[Notification]
  F -->|no| X[Nothing]
```

## Filters

A subscriber can have several filters, and new kinds can be added without touching the publisher:

- by priority: urgent or not
- by type: new task, reminder or heartbeat
- by time: for example only between 9:00 and 17:00
- combined: all of them must match, or any one of them

## Patterns and where they are

| Pattern | Class | Why |
|---|---|---|
| Observer | `Subject`, `Observer`, `ManagingSubscribers` | publishers don't know who is listening |
| Factory | `EventFactory`, `FilterFactory` | creating events and filters in one place |
| Singleton | `ManagingSubscribers`, `EventHistory` | one shared history and one publisher |
| Composite | `CompositeFilter` | several filters behave like one |

## Running it

You need JDK 24 and Maven.

```bash
git clone https://github.com/ruaa-diab/Task-1.git
cd Task-1
mvn test
```

There are 75 JUnit tests. To see the filters and factories in action, run `Main.java` from your IDE.
