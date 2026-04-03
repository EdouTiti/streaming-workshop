# streaming-workshop
This module is about stream processing pipelines.

- **Producer** → Python script
- **Broker** → Redpanda (Kafka-compatible)
- **Processing** → PyFlink
- **Sink** → PostgreSQL
We will build a real-time streaming pipeline step by step.
We will use NYC yellow taxi trip dataset as our data source.

What we will buid at the end:
```bash Producer → Message Broker → Stream Processor → Sink ```
