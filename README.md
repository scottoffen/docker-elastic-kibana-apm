# Local Elastic APM Stack

A local Docker Compose setup for Elasticsearch, Kibana, and APM Server, intended for development use. Application traces and metrics sent to APM Server land in Elasticsearch, where they show up in Kibana's Service Inventory.

## Prerequisites

- Docker and Docker Compose
- At least 2-4 GB of memory available to Docker (Elasticsearch alone is configured for 512 MB heap here, but the JVM and OS overhead add up)

## What's included

| Service | Purpose | Port |
|---|---|---|
| `elasticsearch` | Stores traces, metrics, and logs sent by APM Server | `9200` |
| `kibana` | UI for browsing APM data, including Service Inventory | `5601` |
| `apm-server` | Receives data from APM agents and writes it to Elasticsearch | `8200` |

## Starting the stack

```bash
docker compose up
```

First startup takes a minute or two. Elasticsearch needs to report healthy before Kibana starts, and Kibana needs to report healthy before APM Server starts, so don't be surprised if the logs look idle for a bit while the health checks run.

Once everything is up:

- Kibana: [http://localhost:5601](http://localhost:5601)
- APM Server: `http://localhost:8200` (this is what gives your application's APM agent its server URL)

In Kibana, Service Inventory lives under **Observability > APM > Services**.

## Stopping the stack

```bash
docker compose down
```

Elasticsearch data persists across restarts in the `esdata` volume. If you want a clean slate instead:

```bash
docker compose down -v
```

## Configuration notes

**Security is disabled.** `xpack.security.enabled=false` skips TLS, the `elastic` superuser password, and enrollment tokens, which keeps local setup simple. Don't reuse this configuration anywhere shared or production-like.

**APM Server config lives in `apm-server.yml`**, not in the Compose file. It's mounted read-only into the container, replacing the image's default config rather than layering `-E` flags on top of it. This avoids a config conflict where the image's baked-in `output.elasticsearch` block and an added `output.console` block both try to claim the `output` namespace at once, which APM Server rejects on startup.

**Reducing data volume from your application.** APM agents send periodic system and runtime metrics (CPU, memory, GC, and so on) on a timer, independent of actual request traffic, so you'll see data flowing even when the app is idle. To cut down on that:

- Slow down or disable metrics collection. For the .NET agent, set `MetricsIntervalInMilliseconds` in `appsettings.json`, or `ELASTIC_APM_METRICS_INTERVAL` as an environment variable. A value of `"0s"` disables metrics collection.
- Disable the agent entirely for a given run with `ELASTIC_APM_ENABLED=false` if you don't need APM data at all for that session.

## Troubleshooting

**APM Server exits immediately with `more than one namespace configured accessing 'output'`**
This means two output blocks (for example, `output.elasticsearch` and `output.console`) are both active in the effective config. Check `apm-server.yml` and make sure only one `output.*` block is defined.

**Kibana shows no services under APM**
Confirm your application's APM agent is pointed at `http://localhost:8200` and that it's actually sent at least one transaction. Also confirm APM Server logs show a successful connection to Elasticsearch rather than connection errors.