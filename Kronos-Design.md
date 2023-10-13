Kronos workflow:

1. Mine the log to discover and classify waiting time
2. Query the result from different perspectives

```mermaid
flowchart TD
    Frontend -- 1. processing request --> LB -- 2 --> ProcessingRequests -- 3 --> Queue

    KronosWorker -- 4 --> Queue
    KronosWorker -- 5 --> kdb[(KronosDB)]

    Frontend -- 7. results querying --> LB -- 8 --> KronosBFF -- 9 --> kdb
```