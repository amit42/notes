# 4.5 — MongoDB Atlas and Serverless

> Running MongoDB at production scale yourself means: provisioning machines, configuring replica sets, sizing the disks, monitoring memory, scheduling backups, patching, scaling, handling failures. **MongoDB Atlas** is MongoDB Inc.'s managed offering — all of that runs as a service.

## What Atlas gives you

Atlas is a fully-managed MongoDB cloud service. You define a **cluster** through a UI or API and Atlas:

- Provisions VMs (on AWS, GCP, or Azure — your choice).
- Configures a replica set automatically.
- Handles backups, snapshots, point-in-time recovery.
- Monitors performance, alerts on issues.
- Patches MongoDB versions on a schedule.
- Lets you scale up or out with a slider.
- Manages TLS, authentication, audit logs.

For most teams the math is: paying Atlas costs less than the ops engineer time required to do this yourself.

## Cluster tiers — a quick mental model

Atlas clusters come in three rough tiers:

| Tier | Form factor | Use case |
|---|---|---|
| **Free / Shared** (M0, M2, M5) | Multi-tenant on shared hardware | Hobby, learning, prototyping |
| **Dedicated** (M10 and up) | Dedicated VMs per cluster | Production workloads |
| **Serverless** | Pay-per-operation, no fixed capacity | Variable / spiky workloads |

For anything production, dedicated or serverless. The shared tier is great for the free education tier of this lesson but isn't suitable for revenue-bearing systems.

## The Atlas workflow

A typical setup flow:

### 1. Create a cluster

In the Atlas UI:
- Pick cloud provider + region.
- Pick a cluster tier (M10+, e.g., M30 for a serious starter).
- Pick number of shards (start with 1, add later if needed).
- Click "Create Cluster."

Behind the scenes, Atlas provisions a 3-node replica set in that region.

### 2. Configure access

Two layers:
- **IP allowlist** — which client IPs can connect.
- **Database users** — username / password / roles.

For development: allow your own IP and create a user with `readWrite` on your db. For production: lock down to specific VPC peering / private endpoints, use SCRAM or X.509 auth, scope roles narrowly.

### 3. Get the connection string

Atlas shows you a `mongodb+srv://` connection URI:

```
mongodb+srv://username:password@cluster0.abcde.mongodb.net/myDatabase?retryWrites=true&w=majority
```

The `+srv` form is DNS-based — drivers automatically discover all replica set members.

### 4. Connect from your application

```js
// Node.js
const { MongoClient } = require('mongodb');
const client = new MongoClient(uri);

await client.connect();
const db = client.db('myDatabase');
const result = await db.collection('users').findOne({ name: 'Alice' });
```

```python
# Python
from pymongo import MongoClient
client = MongoClient(uri)
db = client.myDatabase
print(db.users.find_one({'name': 'Alice'}))
```

```csharp
// C#
var client = new MongoClient(uri);
var db = client.GetDatabase("myDatabase");
var users = db.GetCollection<User>("users");
var alice = await users.Find(u => u.Name == "Alice").FirstOrDefaultAsync();
```

The connection string is the same across drivers; only the client API differs.

### 5. Connect from the shell

```bash
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/myDatabase" --username alice
```

You get the same shell experience as a local install — `db.users.find()`, aggregation pipelines, all of it.

## Atlas features beyond hosting

### Backups and PITR

- **Continuous backups** — incremental snapshots ship to S3 / equivalent.
- **Point-in-Time Restore** — recover to any timestamp within the retention window (usually 7-30 days).
- **One-click restore** to a new cluster.

You can't run a production database without backups. Atlas turns this from a project into a checkbox.

### Performance Advisor

A page in the Atlas UI that:
- Identifies slow queries.
- Suggests indexes to create.
- Flags missing indexes that are hurting performance.

It's surprisingly good — often catches things a busy team would miss.

### Realtime monitoring

Built-in dashboards for:
- Ops/sec, query latency, network throughput.
- Replication lag.
- Cache hit rate, disk usage, IOPS.
- Connection counts.

Plus alerting — pages you when something's wrong.

### Triggers and functions

Atlas can run JavaScript on events:
- Database triggers — react to inserts/updates/deletes.
- Scheduled triggers — cron jobs.
- HTTPS endpoints — small serverless functions.

For lightweight glue, this avoids spinning up a separate Lambda/Cloud Function. For heavier business logic, keep it in your application.

### Atlas Search

Lucene-based full-text search bolted on. You can run text queries with relevance scoring, faceting, autocomplete — without managing a separate Elasticsearch cluster.

If your needs are modest, Atlas Search saves you from running another stateful system.

## Serverless — pay per operation

The newer Atlas Serverless option:
- No fixed capacity — scales to zero when idle.
- Pay per read unit (RPU) and write unit (WPU).
- Storage and data transfer billed separately.

Good fit for:
- Spiky workloads (lots of activity at peak hours, quiet otherwise).
- Side projects where you'd otherwise pay for an always-on cluster.
- Variable-tenant SaaS where load is unpredictable.

Not a fit for:
- High-throughput steady-state workloads (RPU/WPU pricing adds up).
- Use cases requiring features not yet supported (the matrix grows over time).

Treat serverless as a default for new or low-traffic projects, switch to a dedicated cluster once you have predictable load.

## Self-hosted vs Atlas — the decision

| Concern | Self-hosted | Atlas |
|---|---|---|
| Initial cost | Free (just compute) | Paid from M10 onward |
| Ops burden | Significant | Almost zero |
| Tuning expertise needed | Yes | Light |
| Compliance / data residency | You control it | Atlas covers most regions + compliance regimes |
| Speed of provisioning | Hours-days | Minutes |
| Disaster recovery | DIY | Built-in |

For greenfield projects, **start on Atlas**. The cost of operating MongoDB yourself is almost always higher than the Atlas bill once you account for engineering time.

Move off Atlas only if:
- Your scale is so large that the bill is a meaningful percent of revenue.
- You have a regulated environment that demands self-hosting.
- You have dedicated DBAs already managing other databases.

## The wider lesson

This pattern — "you can run it yourself OR pay a vendor to run it as a service" — applies to nearly every modern data store:

| Self-hosted | Managed |
|---|---|
| Postgres | RDS, Aurora, CloudSQL, Neon, Supabase |
| MongoDB | Atlas |
| Redis | ElastiCache, MemoryDB, Upstash |
| Kafka | Confluent Cloud, MSK |
| Elasticsearch | Elastic Cloud, OpenSearch on AWS |

Almost every team should default to the managed offering. Only justify the self-hosted path with concrete numbers.

This concludes the MongoDB chapter. Next: cross-cutting decisions — SQL vs NoSQL, data modeling tradeoffs, performance tuning, migrations.
