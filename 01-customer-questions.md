# The 13 customer questions

[Back to the overview](README.md) · [More questions](02-more-questions.md) · [llm-d-async](03-llm-d-async.md)

Each answer has a **Say it** part to read out loud, then detail for follow-ups. "3.6" means Red Hat OpenShift AI 3.6. "Upstream" means the open source llm-d project.

1. [Security, TLS, gateways and clusters](#1-security-tls-gateways-and-clusters)
2. [Input size and examples](#2-input-size-and-examples)
3. [What happens without flow control](#3-what-happens-without-flow-control)
4. [What storage is needed](#4-what-storage-is-needed)
5. [What is stored in PostgreSQL](#5-what-is-stored-in-postgresql)
6. [Queue configuration and gates](#6-queue-configuration-and-gates)
7. [Which metrics the Prometheus gates use](#7-which-metrics-the-prometheus-gates-use)
8. [Budget and saturation in customer words](#8-budget-and-saturation-in-customer-words)
9. [Measuring and speeding up batch](#9-measuring-and-speeding-up-batch)
10. [Merge policy and lanes](#10-merge-policy-and-lanes)
11. [Flow control settings for batch](#11-flow-control-settings-for-batch)
12. [How you know a job failed](#12-how-you-know-a-job-failed)
13. [Tenants and priority](#13-tenants-and-priority)

---

## 1. Security, TLS, gateways and clusters

> **Say it:** Batch Gateway doesn't check passwords itself. Your gateway checks who the user is, then passes the user's name to Batch Gateway, and each user only sees their own jobs and files. You can encrypt every connection, and inside the cluster you have to turn that on. It works with the gateway you already have.

### Who checks what

```mermaid
flowchart LR
    U["User"] -->|"HTTPS + token"| G["Your gateway<br/>checks the token,<br/>limits request rate"]
    G -->|"adds tenant name"| A["Batch API server<br/>filters everything<br/>by tenant"]
    A --> P["Processor"] --> D["Dispatcher"]
    D -->|"user's own token<br/>+ request"| R["Model route<br/>may this user<br/>use this model?"]
    R --> V["vLLM"]
```

There are two separate checks. The first is "may you use the batch API?", at upload time. The second is "may you use this model?", on every single request. So a user can create a batch and still see lines fail with 403 if they have no access to the model. That is by design.

The second check works because the user's `Authorization` header is passed along with each request. Two things follow from that:

- The header is saved with the job record in PostgreSQL, and travels in the request queue. Treat both as sensitive.
- If the user's token expires before the job finishes, later requests can be refused. Use a token that lasts as long as the job, such as one for a service account.

### TLS, connection by connection

| Connection | Default | How to turn on TLS |
|---|---|---|
| User to gateway | Set by your gateway | HTTPS listener on the Gateway |
| Gateway to batch API server | Off | `spec.tls`, with your own Secret or cert-manager. Minimum is TLS 1.2 |
| Dispatcher to llm-d Router | Off | `asyncConfig.tls` with a CA. Add a client certificate for mutual TLS |
| To PostgreSQL | Set by the URL | `sslmode=require` in the URL to encrypt, `verify-full` to also check the server's certificate |
| To Redis or Valkey | Set by the URL | `rediss://` in the URL |
| To S3 | Set by the URL | `https://` endpoint |
| Health and metrics ports | Plain HTTP | Keep them inside the cluster |

```yaml
apiVersion: batch.llm-d.ai/v1alpha1
kind: LLMBatchGateway
metadata:
  name: batch-gateway
  namespace: batch-api
spec:
  secretRef:
    name: batch-gateway-secrets      # database URL, S3 key
  tls:                               # gateway to batch API server
    enabled: true
    certManager:
      issuerName: my-issuer
      issuerKind: ClusterIssuer
      dnsNames:
        - batch.example.com
  httpRoute:                         # attach to a gateway you already have
    enabled: true
    parentRefs:
      - name: my-existing-gateway
        namespace: openshift-ingress
  fileStorage:
    s3:
      bucket: batch-files
      region: us-east-1
      endpoint: https://s3.example.com
  apiServer: {}
  gc: {}
  processor:
    modelGateways:
      llama-3:
        inferencePoolName: llama-pool
        inferenceObjective: batch-low
    asyncConfig:
      resultPollTimeout: 30s
      inferenceGateway:
        url: https://llm-gateway.example.com
      tls:                           # dispatcher to llm-d Router
        secretName: router-certs
        caCertKey: ca.crt
        certKey: tls.crt             # these two lines add mutual TLS
        keyKey: tls.key
      sql: {}
```

When the API server uses TLS, the gateway also has to be told to use TLS toward it, for example with an Istio `DestinationRule`.

### Does it need a new gateway?

No. "Batch Gateway" is the name of the application. It is not a Kubernetes Gateway. It creates a route (`HTTPRoute`) that attaches to a gateway you already have, and that route is off until you enable it.

The upstream deployment guide does add a second, internal-only gateway. The reason is rate limits: chat users have a limit on tokens per minute, and the second gateway lets batch skip that limit while still checking model access. It is a design choice, not a requirement.

### Can the models and Batch Gateway be in different clusters?

By configuration, yes. The dispatcher only needs a URL it can reach, and it supports HTTPS with your own CA and mutual TLS. The `inferencePoolName` in the resource is only used to name the queue. The operator does not look the pool up.

I found no document or test that covers this setup, so offer it as something to try in a proof of concept, not as a supported design. Four things need care:

| Topic | What to plan for |
|---|---|
| Load metrics | The dispatcher must be able to read metrics from the model cluster. In 3.6 it can't send a token to Prometheus, so use an endpoint that needs none, or a gate that doesn't use metrics |
| User tokens | A Kubernetes token from cluster A is normally not valid in cluster B. Use an identity provider that both clusters trust, or an API key |
| Priority objects | The low-priority `InferenceObjective` has to exist in the model cluster |
| Network | Use mutual TLS, and expect added delay on each request |

Keep PostgreSQL and the queue near Batch Gateway, and let only the model calls cross clusters.

### Built-in protection

- Containers run as non-root, with a read-only filesystem and no extra Linux capabilities. This fits OpenShift's `restricted-v2` policy.
- Asking for another tenant's job returns 404, so nobody can even find out that it exists.
- Each tenant's files go in a folder named with a hash of the tenant ID.

**The one rule to stress:** only the authenticating gateway may reach the API server. In 3.6 the server trusts the tenant header (`X-MaaS-Username`), and a request without one runs as the `default` tenant. The operator doesn't create a network policy in 3.6, so add your own. Upstream since v1.1.0 rejects a missing tenant with 401, asks the gateway for a shared token, and offers a network policy in the chart.

---

## 2. Input size and examples

> **Say it:** You send one text file with one request per line. It can hold up to 50,000 requests and 200 megabytes by default, and an administrator can raise both.

| Limit | Default |
|---|---|
| File size | 200 MiB |
| Requests per file | 50,000 lines |
| API paths per batch | One, for example `/v1/chat/completions` |
| Models per file | Several are allowed. Each one must be configured |
| `custom_id` | Required, and unique in the file |
| Streaming | Not allowed (`"stream": true` fails the batch) |
| `completion_window` | Any duration such as `30m`, `24h` or `168h`. **`7d` is rejected**, so write `168h` |
| Labels (`metadata`) | 16 entries, 64-character keys, 512-character values |

Allowed paths are `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/responses` and `/v1/moderations`. An administrator can add others, such as `/v1/classify`, with `extraEndpoints`. The model server must support the path too.

### Example: a file

`requests.jsonl`, one request per line:

```json
{"custom_id":"review-001","method":"POST","url":"/v1/chat/completions","body":{"model":"llama-3","max_tokens":50,"messages":[{"role":"system","content":"Label the review as positive or negative."},{"role":"user","content":"The delivery was late but the staff were kind."}]}}
{"custom_id":"review-002","method":"POST","url":"/v1/chat/completions","body":{"model":"llama-3","max_tokens":50,"messages":[{"role":"system","content":"Label the review as positive or negative."},{"role":"user","content":"Broke after two days."}]}}
```

With the OpenAI Python SDK:

```python
from openai import OpenAI

client = OpenAI(base_url="https://batch.example.com/v1", api_key="YOUR_TOKEN")

# 1. Upload the file
f = client.files.create(file=open("requests.jsonl", "rb"), purpose="batch")

# 2. Start the batch
batch = client.batches.create(
    input_file_id=f.id,
    endpoint="/v1/chat/completions",
    completion_window="24h",
)

# 3. Check on it
batch = client.batches.retrieve(batch.id)
print(batch.status, batch.request_counts)

# 4. Download the answers when it is done
if batch.output_file_id:
    print(client.files.content(batch.output_file_id).text)
```

The same with curl:

```bash
curl -X POST https://batch.example.com/v1/files \
  -H "Authorization: Bearer $TOKEN" \
  -F purpose=batch -F file=@requests.jsonl

curl -X POST https://batch.example.com/v1/batches \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"input_file_id":"file_...","endpoint":"/v1/chat/completions","completion_window":"24h"}'
```

One line of the output file:

```json
{"id":"...","custom_id":"review-001","response":{"status_code":200,"request_id":"...","body":{"choices":[{"message":{"role":"assistant","content":"positive"}}],"usage":{"prompt_tokens":31,"completion_tokens":2}}},"error":null}
```

Match answers to questions with `custom_id`.

### Example: a single request

The Batch API has no call for one request. There are three choices:

1. **A file with one line.** This works, and is fine for a test.
2. **The normal chat API.** Best when a person is waiting for the answer.
3. **llm-d-async on its own.** Best when an application produces requests one at a time and can wait. It puts a message on a queue:

```json
{
  "id": "review-001",
  "created": 1798550400,
  "deadline": 1798554000,
  "payload": {
    "model": "llama-3",
    "messages": [{"role": "user", "content": "Broke after two days."}],
    "max_tokens": 50
  }
}
```

---

## 3. What happens without flow control

> **Say it:** Batch still works. What you lose is the router's ability to put chat first when the GPUs are full. We recommend turning flow control on for any model that serves both chat and batch.

Flow control is a feature of the llm-d Router. **It is off by default.** Batch Gateway doesn't need it to run.

| | Flow control on | Flow control off |
|---|---|---|
| GPUs are full | Requests wait in line, chat first | No line in the router. Requests pile up inside vLLM |
| Batch with low priority set (below 0) | Waits in its own line | Rejected with 429 when full, then retried by the dispatcher |
| Batch with no priority set | Priority 0 | Same as chat. **Nothing protects chat** |
| Nearest deadline first | Yes, in the router | No |
| Fair sharing between tenants | Possible | No |
| Stopping running batch work for chat | Possible (off by default) | No |
| `prometheus-saturation` gate | Works | **Metric doesn't exist, so the gate stays open** |
| `prometheus-budget` gate | Reads the router's queue | Reads vLLM's waiting line, and closes much later |

The two bold cells are the trap. With flow control off, `prometheus-saturation` finds no metric. Its default is to stay open, so batch runs with no limit and no error message.

**If the customer can't turn flow control on:**

1. Set an `inferenceObjective` with a priority below 0 for each batch model.
2. Use a gate that doesn't need flow control. `local-max-concurrency` is a fixed cap. `endpoint-scrape` can read `vllm:num_requests_waiting` directly.
3. Keep the number of workers small. Workers are the hard limit on how many batch requests run at once.
4. Or set `fallback: "1"` on `prometheus-saturation`, so that a missing metric stops batch.

---

## 4. What storage is needed

> **Say it:** You need two things: a PostgreSQL database for job records, and a place for files, which is S3 or a shared volume. The request queue can live in the same PostgreSQL, or in Redis or Valkey if you already run it.

```mermaid
flowchart TB
    subgraph Must["Always needed"]
        PG[("PostgreSQL<br/>job and file records")]
        F[("Files: pick one<br/>S3 or shared volume (PVC)")]
    end
    subgraph Pick["Request queue: pick one"]
        PQ[("PostgreSQL")]
        RQ[("Redis or Valkey")]
    end
    subgraph Temp["Temporary"]
        W["Processor work disk<br/>10 GiB per pod"]
    end
```

| Storage | Used for | Required? | Notes |
|---|---|---|---|
| **PostgreSQL** | Job and file records, job queue, progress | Yes | Version 12 or later upstream |
| **S3-compatible storage** | Input files, answers, output files | S3 or PVC | Best for production |
| **Shared volume (PVC)** | The same files | S3 or PVC | Needs **ReadWriteMany** once pods run on different nodes |
| **Google Cloud Storage** | The same files | Upstream only | Not in the 3.6 operator |
| **Redis or Valkey** | Request and answer queue | Only if you pick this queue | Redis 6+ or Valkey 8+ |
| **PostgreSQL as queue** | Request and answer queue | Only if you pick this queue | Marked experimental upstream |
| **Processor work disk** | A temporary copy of each input file | Automatic | Limits how many jobs one processor takes |

Prometheus isn't storage for Batch Gateway, but the Prometheus gates need it.

**Which queue to recommend:**

- **PostgreSQL:** one less system to run, and it shares the database's backups. Upstream marks it experimental. In 3.6 an answer can be lost if a processor crashes at the wrong moment, and that request runs again.
- **Redis or Valkey:** the upstream recommendation for production. A finished answer survives a processor crash. Turn on persistence, and don't let Redis evict keys.

**Sizing notes:**

- Each finished request is first saved as its own small object in S3. A 50,000-request batch means about 50,000 small writes before the final file is built.
- Add an S3 lifecycle rule to clean up unfinished multipart uploads.
- With the PostgreSQL queue, count connections. Each processor opens up to 8 for the queue and each dispatcher up to 32, on top of the pools for job records.

---

## 5. What is stored in PostgreSQL

> **Say it:** Batch Gateway stores the job's record: who owns it, its status, and which requests are done. The prompts and answers are in the files, not in those tables. If you also use PostgreSQL as the queue, prompts and answers do pass through it, and are removed as they are processed.

### Batch Gateway tables

| Table | One row for | What it holds |
|---|---|---|
| `batch_items` | Each batch | Tenant, status, deadline (used as priority), which processor owns it, the lease, saved headers |
| `batch_entries` | Each request in a batch | `custom_id`, status, number of tries, where the answer is stored, its size and checksum. **No prompt or answer** |
| `file_items` | Each file | Tenant, name, size, purpose, expiry. Not the content |
| `batch_events` | Each event | Mostly "cancel this job" |

"Saved headers" includes the user's `Authorization` header by default. Tell a security-minded customer about this before they find it.

### llm-d-async tables (only when PostgreSQL is the queue)

| Table | What it holds |
|---|---|
| `async_requests` | Requests waiting or running, **with the prompt** and the deadline |
| `async_results` | Answers waiting for the processor to collect, **with the answer text** |
| `async_partitions` | Which dispatcher works on which share of the queue |
| `async_dispatchers` | Which dispatchers are alive |
| `async_quota_*` | Counters for the `sql-quota` gate |

Each queue is split into 64 shares, and every request falls into one of them. A dispatcher takes a 30-second lease on its shares. If it dies, the lease runs out and another one can take over. These shares are a column in the table, not PostgreSQL's own table partitioning.

### If the queue is Redis or Valkey

Requests sit in a **sorted set**, sorted by deadline, so the most urgent is always first. Answers go into a list. The Batch Gateway tables stay in PostgreSQL either way.

```mermaid
flowchart LR
    B["batch_items<br/>1 row per job"] --> E["batch_entries<br/>1 row per request"]
    E -->|"sent"| Q["async_requests<br/>prompt + deadline"]
    Q -->|"model answers"| R["async_results<br/>answer"]
    R -->|"saved to S3,<br/>then row removed"| S[("S3<br/>answer")]
    S -.->|"location + checksum"| E
```

---

## 6. Queue configuration and gates

> **Say it:** Each model gets its own queue, so one busy model doesn't block another. On each queue you can put a gate, which decides when batch is allowed to go. If you set up nothing, a queue is created for you, but it has no gate, so nothing holds batch back.

### What is required

| Setting | Required? | What it does |
|---|---|---|
| `modelGateways.<model>.inferencePoolName` | Yes | Names the queue: `llm-d-async:requests:<pool>` |
| `modelGateways.<model>.inferenceObjective` | Strongly advised | Gives batch its low priority |
| `asyncConfig.redis` or `asyncConfig.sql` | One of them | Which queue system to use |
| `asyncConfig.inferenceGateway.url` | Yes, here or per queue | Where to send requests |
| `asyncConfig.resultPollTimeout` | Yes | Use `30s` |
| `asyncConfig.prometheusURL` | With any `prometheus-*` gate | Where to read metrics |
| `queuesConfig` | No | Needed to put a different gate or worker pool on each queue |
| `workerPools` | No | Defaults to one pool named `default` with 8 workers |

If you do write `queuesConfig`, list **every** model's queue exactly once. The operator rejects missing and extra queues.

### A complete example

```yaml
apiVersion: batch.llm-d.ai/v1alpha1
kind: LLMBatchGateway
metadata:
  name: batch-gateway
  namespace: batch-api
spec:
  secretRef:
    name: batch-gateway-secrets
  fileStorage:
    s3:
      bucket: batch-files
      region: us-east-1
      endpoint: https://s3.example.com
  apiServer:
    replicas: 2
  gc:
    replicas: 1
  processor:
    replicas: 2
    config:
      sendFairnessHeader: true
    modelGateways:
      llama-3:
        inferencePoolName: llama-pool
        inferenceObjective: batch-low
      embed-small:
        inferencePoolName: embed-pool
        inferenceObjective: batch-low
    asyncConfig:
      resultPollTimeout: 30s
      inferenceGateway:
        url: http://llm-gateway.models.svc:80
      prometheusURL: http://prometheus.models.svc:9090
      workerPools:
        - name: default
          workers: 64
        - name: embed
          workers: 32
      redis:                          # or "sql:" with the same queuesConfig
        batchSize: 64
        pollIntervalMs: 1000
        queuesConfig:
          - name: llm-d-async:requests:llama-pool
            workerPoolID: default
            gateType: prometheus-saturation
            gateParams:
              pool: llama-pool
              threshold: "0.8"
              fallback: "1"           # no metric means stop, not go
          - name: llm-d-async:requests:embed-pool
            workerPoolID: embed
            gateType: local-max-concurrency
            gateParams:
              limit: "32"
```

> **Don't copy the gate settings from the `..._async.yaml` sample in the operator repository.** It sets `prometheus_url` and `saturation_threshold`, which the gate doesn't read, and leaves out `pool`, which it needs. I ran those settings through the 3.6 gate code and it refused them with "inference pool name is required".

### How many gates are there?

**13 types in the 3.6 code.** Upstream has 14 in v1.1.0 and 15 on today's main branch. Red Hat's 3.6 article covers the eight marked with a star, so stay with those for an OpenShift AI customer.

| Gate | In plain words | If it can't read its data |
|---|---|---|
| ⭐ `constant` | Always open | Not applicable |
| ⭐ `prometheus-saturation` | Slow down as the models fill up | **Stays open** |
| ⭐ `prometheus-budget` | Send only as much as there is room for | Closes |
| ⭐ `prometheus-query` | Use your own Prometheus query | Closes |
| ⭐ `endpoint-scrape` | Read a metrics page directly, without Prometheus | Closes |
| ⭐ `local-max-concurrency` | Never more than N at once | Not applicable |
| ⭐ `composite` | Combine gates. All must agree | Each keeps its own rule |
| ⭐ `wait-on-refuse` | Hold the request and ask again, instead of returning it to the queue | Same as the gate inside |
| `redis` | Another system writes the allowed amount in Redis | See the upstream reference |
| `redis-leased-rate` | Another system sets a maximum rate that must be renewed | Closes |
| `redis-quota` | A limit per user or team, counted in Redis | See the upstream reference |
| `sql-quota` | The same, counted in PostgreSQL (experimental) | See the upstream reference |
| `tier-priority-admission` | When full, decide by priority tier who waits and who is refused | Follows the gate inside |
| `inference-pool-ready` | Wait until the model has a running pod (upstream v1.1.0) | Closes |
| `response-feedback` | Learn the right speed from the router's answers (upstream main) | Not applicable |

A gate can sit in two places:

```mermaid
flowchart LR
    Q1[("Queue A")] --> G1{"Queue gate"}
    Q2[("Queue B")] --> G2{"Queue gate"}
    G1 --> M["Merge"]
    G2 --> M
    M --> PG{"Pool gate"}
    PG --> W["Workers"] --> R["llm-d Router"]
```

- **On a queue:** it controls how many requests are taken from the queue. Budget gates belong here, because here they can send *less*, not only stop or go.
- **On a worker pool:** it is a stop-or-go check just before sending. `wait-on-refuse` and `tier-priority-admission` only work here.

**Watch the spelling.** An unknown gate name doesn't fail. It becomes an always-open gate. I confirmed this in the 3.6 code with `prometheus-saturaton`.

---

## 7. Which metrics the Prometheus gates use

> **Say it:** They use the llm-d Router's metrics first, because the router sees all the pods of a model at once. Those numbers come from vLLM. One gate can also read vLLM directly as a backup.

| Gate | Metric it reads | Comes from | Needs flow control? |
|---|---|---|---|
| `prometheus-saturation` | `llm_d_epp_flow_control_pool_saturation` | llm-d Router | **Yes** |
| `prometheus-budget`, first choice | `llm_d_epp_flow_control_queue_size` | llm-d Router | Yes |
| `prometheus-budget`, second choice | `llm_d_epp_per_endpoint_queue_size` | llm-d Router, filled from vLLM's waiting count | No |
| `prometheus-budget`, last choice | `vllm:num_requests_running` | vLLM | No, but needs an `inference_pool` label |
| `prometheus-query` | Whatever you write | Your choice | Your choice |
| `endpoint-scrape` | Any metric on a page you name | Your choice | No |

The budget gate also uses `llm_d_epp_ready_endpoints` to know how many pods are running.

```mermaid
flowchart LR
    V["vLLM pods<br/>num_requests_waiting<br/>num_requests_running<br/>kv_cache_usage_perc"] --> R["llm-d Router<br/>combines all pods<br/>into one number"]
    R --> P[("Prometheus")]
    V -.->|"backup"| P
    P --> G["Gate in the dispatcher"]
```

**Three points for a technical audience:**

- The gate keeps a reading for 5 seconds by default (`prometheusCacheTTL`), and Prometheus itself reads only every so often. So a gate reacts within seconds, not instantly. The router's flow control covers the gap.
- In 3.6 the dispatcher can't send a login token to Prometheus or trust a custom CA for it. OpenShift's built-in monitoring needs both, so use a separate Prometheus that doesn't ask for a token, and restrict who can reach it. The operator's main branch has since added `prometheusAuth`.
- Check that it is really measuring: `llm_d_async_async_gate_metric_source_available` is 1 when the gate has a real reading and 0 when it is using its fallback. Alert on 0.

---

## 8. Budget and saturation in customer words

> **Say it:** Think of a restaurant. Saturation is how full the restaurant is. Budget is how many walk-in guests the host will let in right now. Chat users have reservations, so some tables are always kept for them. Batch is the walk-in line.

| Word | Restaurant | In the system |
|---|---|---|
| Saturation | How full it is | 0 is empty, 1 is full |
| Threshold | "Stop walk-ins at 80% full" | `threshold: "0.8"` |
| Budget | How many walk-ins now | 0 to 1, a share of the normal pull |
| Baseline | Tables always kept free | `baseline: "0.05"`, so 5% |
| Fallback | What the host does when the counter breaks | Open or closed |

### `prometheus-saturation`: "how full are we?"

The router scores each pod on two things and keeps the worse one, then averages all pods:

- waiting requests ÷ 5
- KV cache used ÷ 80%

The KV cache is the GPU memory that holds running conversations. Example: 2 requests waiting (2 ÷ 5 = 0.4) and 60% of the KV cache used (0.6 ÷ 0.8 = 0.75) gives a saturation of **0.75**.

### `prometheus-budget`: "how much room is left?"

```
room left = 1 − (current load ÷ total capacity)
total capacity = ready pods × max_concurrency
budget = room left − 5% reserve
```

Example: 4 pods × 100 = 400 places. With a load of 100, the room left is 75%. After the 5% reserve, the budget is **70%**.

### What the budget does

The budget multiplies the number of requests pulled each second. I ran these numbers through the 3.6 gate code, with default settings:

| How full | Saturation gate budget | Pulled of 10 | Pulled of 64 | Budget gate budget | Pulled of 10 | Pulled of 64 |
|---|---|---|---|---|---|---|
| 0% | 0.80 | 8 | 51 | 0.95 | 9 | 60 |
| 50% | 0.30 | 3 | 19 | 0.45 | 4 | 28 |
| 75% | 0.05 | **0** | 3 | 0.20 | 2 | 12 |
| 80% | 0 | 0 | 0 | 0.15 | 1 | 9 |
| 95% | 0 | 0 | 0 | 0 | 0 | 0 |
| No metric | **1.00** | **10** | **64** | 0 | 0 | 0 |

Two lessons for the customer:

- With the default `batchSize` of 10, batch can stop before the limit, because parts of a request are rounded down. A bigger `batchSize` gives a smoother slowdown.
- The last row shows the opposite defaults. Without metrics, saturation lets everything through, and budget stops everything.

### Which one to pick

| Situation | Pick |
|---|---|
| Chat and batch share a model, flow control is on | `prometheus-saturation` with `fallback: "1"` |
| You know how many requests a pod can handle | `prometheus-budget` with `max_concurrency` set to that number |
| No Prometheus | `endpoint-scrape` or `local-max-concurrency` |

**Be careful with `prometheus-budget` defaults.** Its load number counts *waiting* requests for its first two metrics, not running ones. Without flow control, upstream says a pod can hold roughly 350 requests before the gate closes, not the 95 you would expect. So measure what one pod handles, and set `max_concurrency` to that.

---

## 9. Measuring and speeding up batch

> **Say it:** We measure how many requests per second finish, and whether each job makes its deadline. The speed is simple: the number of workers divided by the seconds each request takes. The default is set low to be safe, so the first step is to raise the workers and watch chat latency.

### What to measure

| Question | Metric |
|---|---|
| How long does a job take, start to end? | `batch_job_e2e_latency_seconds` |
| How long do jobs wait to start? | `job_queue_wait_duration_seconds` |
| Do jobs miss their deadline? | `jobs_processed_total{result="expired"}` |
| How many requests are waiting? | `llm_d_async_async_broker_backlog` |
| Are all workers busy? | `llm_d_async_async_inflight_requests` ÷ `llm_d_async_async_pool_worker_limit` |
| Is the gate holding batch back? | `llm_d_async_async_dispatch_budget` |
| How long does the model take? | `llm_d_async_async_inference_latency_time_millis` |
| How many tokens? | `batch_request_prompt_tokens_total`, `batch_request_generation_tokens_total` |
| **Is chat still fast?** | Time to first token for chat users. This is the number that proves the value |

### The two speed limits

```
worker limit = workers ÷ seconds per request
pull limit   = batchSize × budget ÷ poll interval     (per queue)
```

The real speed is the lower of the two, as long as the GPUs can keep up. For a 50,000-request job where each request takes 2 seconds and the gate is fully open:

| Setup | Worker limit | Pull limit | Time for the job |
|---|---|---|---|
| Defaults: 8 workers, pull 10 per second | **4 per second** | 10 per second | about 3 h 30 min |
| 64 workers only | 32 per second | **10 per second** | about 1 h 25 min |
| 64 workers and `batchSize: 64` | **32 per second** | 64 per second | about 26 min |

Raising only the workers isn't enough. Raise `batchSize` too. These times are arithmetic, not a test.

### Published numbers you can quote

The upstream project measured llm-d-async with Llama-3.1-8B on one H100 with 80 GB, with answers of about 256 tokens:

| Workers | Requests per second | Average seconds |
|---|---|---|
| 8 | 4.2 | 1.9 |
| 64 | 24.1 | 2.6 |
| 128 | 35.8 | 3.6 |
| **192** | **40.4** | **4.7** (best balance) |
| 256 | 44.3 | 5.8 |
| 512 | 61.4 | 9.7 (errors in repeated runs) |

Source: [Async Processor Operations](https://github.com/llm-d/llm-d/blob/main/docs/operations/components/async-processor.md). Batch had the GPU to itself, so expect less on a GPU shared with chat. The Batch Gateway repository has a benchmark tool that compares setups, but no published results. Don't promise a number before testing with the customer's model.

### How to speed it up, in order

1. **Find the limit first.** Workers all busy? Add workers. Budget near 0? The GPUs are busy with chat, and more workers won't help.
2. **Raise `workers`**, then `batchSize`. For 64 workers, start with a `batchSize` of 32 to 64.
3. **Give each busy model its own worker pool**, so a slow model doesn't hold up a fast one.
4. **Use the same system prompt on many lines.** Batch Gateway groups requests with the same model and system prompt, so vLLM can reuse work it has already done.
5. **Limit `max_tokens`.** Long answers are the most common reason for slow requests.
6. **Add model pods**, or run big jobs at night.
7. **Add processor replicas** when many jobs wait to start. Each processor runs up to 5 jobs at a time.
8. **Check the database and S3** if the workers are idle but jobs are still slow.

---

## 10. Merge policy and lanes

> **Say it:** When several queues share the same workers, something has to decide who goes next. That is the merge policy. The default picks at random, so every queue gets a turn. The other option sorts requests into priority lanes, like boarding groups at an airport.

**For a 3.6 customer:** the operator doesn't expose the merge policy, so you get the default. To favor one model over another in 3.6, use separate worker pools. Lanes are available with upstream llm-d-async.

### Default: `random-robin`

```mermaid
flowchart LR
    A[("Queue A")] --> M{"Pick one<br/>at random"}
    B[("Queue B")] --> M
    C[("Queue C")] --> M
    M --> W["Shared workers"]
```

Every queue with work gets a turn over time. No queue is more important than another.

### Option: `tier-priority` with six lanes

```mermaid
flowchart TB
    IN["Requests from all queues"] --> S{"Sort by<br/>share and tier"}
    S --> L0["Lane 0: within quota, interactive"]
    S --> L1["Lane 1: within quota, async"]
    S --> L2["Lane 2: within quota, batch"]
    S --> L3["Lane 3: over quota, interactive"]
    S --> L4["Lane 4: over quota, async"]
    S --> L5["Lane 5: over quota, batch"]
    L0 --> W["Workers take from the<br/>lowest lane number that has work"]
    L1 --> W
    L2 --> W
    L3 --> W
    L4 --> W
    L5 --> W
```

Two labels decide the lane:

| Label | Values | Where it comes from |
|---|---|---|
| **Tier** | `interactive`, `async`, `batch` | A label on the queue. Missing means `batch` |
| **Share** | `reserved` (within quota) or `overflow` (over quota) | A quota gate in `classifying` mode. Missing means `overflow` |

The rules:

- Lane 0 goes first. Lane 5 only runs when lanes 0 to 4 are empty.
- Someone within their quota always goes before someone over it, even if the second one is interactive.
- Inside a lane, the queues take turns.
- The order is strict, so **lane 5 can wait a long time** if the higher lanes stay busy. Quotas keep that from happening.
- Each lane can also send a different priority to the router.

An everyday way to say it: *"Boarding by group. Group 0 boards first. Inside a group, each family takes a turn. If you brought more bags than your ticket allows, you move to a later group."*

### Each worker pool merges separately

```mermaid
flowchart LR
    Q1[("Queue A")] --> M1["Merge"]
    Q2[("Queue B")] --> M1
    Q3[("Queue C")] --> M2["Merge"]
    M1 --> P1["Pool 1 workers"] --> G1["Model 1"]
    M2 --> P2["Pool 2 workers"] --> G2["Model 2 (slow)"]
```

If Model 2 is slow, only Pool 2 waits. Pool 1 keeps going.

Upstream configuration, in the llm-d-async Helm chart:

```yaml
ap:
  requestMergePolicyConfig:
    type: tier-priority
    parameters:
      lane_objectives:
        reserved-interactive: premium
        overflow-batch: best-effort
```

The operator's main branch, after 3.6, adds `requestMergePolicyConfig`. It has no setting for the tier label on a queue yet, so every queue would count as `batch`.

---

## 11. Flow control settings for batch

> **Say it:** Yes, but it is a small change. You keep the same router and add a second, lower-priority line for batch. Chat always goes first, and batch uses what is left.

| | Chat line | Batch line |
|---|---|---|
| Priority | 100 (or 0, if chat sets nothing) | **-1** |
| Who goes next | Users take turns | The most urgent deadline |
| Waiting too long | 30 seconds | 120 seconds, then the dispatcher tries again |
| When the GPUs are full | Waits, first in line | Waits behind all chat |

You need two pieces.

**1. A low priority for batch**, in the same namespace as the model:

```yaml
apiVersion: llm-d.ai/v1
kind: InferenceObjective
metadata:
  name: batch-low
spec:
  priority: -1
  poolRefs:
    - group: inference.networking.k8s.io
      name: llama-pool
```

Chat needs nothing. Requests without an objective get priority 0, which is already above -1.

**2. Flow control in the router**, with two lines:

```yaml
apiVersion: llm-d.ai/v1
kind: EndpointPickerConfig
featureGates:
  - flowControl
plugins:
  - type: round-robin-fairness-policy
  - type: global-strict-fairness-policy
  - type: slo-deadline-ordering-policy
  - type: fcfs-ordering-policy
  - type: utilization-detector
    parameters:
      queueDepthThreshold: 5
      kvCacheUtilThreshold: 0.8
flowControl:
  defaultRequestTTL: 30s
  priorityBands:
    - priority: 100
      fairnessPolicyRef: round-robin-fairness-policy
      orderingPolicyRef: fcfs-ordering-policy
    - priority: -1
      defaultRequestTTL: 120s
      fairnessPolicyRef: global-strict-fairness-policy
      orderingPolicyRef: slo-deadline-ordering-policy
  saturationDetector:
    pluginRef: utilization-detector
```

In OpenShift AI, your own router config **replaces** the generated one. It isn't merged. Start from the config that is running now, and add these parts to it.

**Good follow-up answers:**

- *"Is batch rejected when the GPUs are full?"* With flow control on, batch waits in its line first. It gets a 429 if it waits too long or the line is full, and the dispatcher retries. With flow control off, batch below priority 0 is rejected right away. The upstream guide describes the second behavior for both cases, but the router code (v1.0.0) shows the difference.
- *"Can chat push out batch work that is already running?"* Yes, if you set `enableEviction: true`. The stopped request starts again later from the beginning, so some GPU work is repeated.
- *"Why do I need a gate and flow control?"* The gate decides **how much** batch to send. Flow control decides **who goes first** once requests arrive. The gate keeps the line short, and flow control protects chat during a sudden rush.

---

## 12. How you know a job failed

> **Say it:** You check the job's status through the API, like with OpenAI. There is no email or webhook built in. For operations, there are ready-made Prometheus alerts that can go to Slack, email or PagerDuty through your existing Alertmanager.

### Job states

```mermaid
stateDiagram-v2
    [*] --> validating
    validating --> in_progress
    validating --> failed: bad input file
    in_progress --> finalizing
    in_progress --> expired: deadline passed
    in_progress --> cancelling: user cancels
    in_progress --> failed: system error
    finalizing --> completed
    cancelling --> cancelled
    completed --> [*]
    failed --> [*]
    expired --> [*]
    cancelled --> [*]
```

This is simplified. A job can also be cancelled, or run out of time, before it starts.

### What went wrong, and where to look

| What happened | Status | Where to look |
|---|---|---|
| One bad line in the file (broken JSON, repeated `custom_id`, wrong path) | `failed`, the **whole batch** | In 3.6, the processor's logs. The upstream main branch also puts the line number in `errors` |
| Model name isn't configured | `completed`, with failed lines | Error file, `model_not_found` |
| The model refused a request (400, 403) | `completed`, with failed lines | **Output file**, `response.status_code` |
| Busy or temporary error (429, 5xx) | Retried until the deadline | Nothing to do |
| Out of time | `expired` | Finished answers are in the output file. The rest are in the error file as `batch_expired` |

So the check for "did it work?" needs three parts:

```python
batch = client.batches.retrieve(batch_id)

ok = batch.status == "completed" and batch.request_counts.failed == 0
if not ok:
    print("Needs attention:", batch.status, batch.request_counts)
    if batch.error_file_id:
        print(client.files.content(batch.error_file_id).text)
```

If the customer wants a message for each job, a small scheduled script like this one can call their chat or ticket system.

### Ready-made alerts

They are **off by default**. In 3.6, set `monitoring.enabled: true` and `prometheusRule.enabled: true`.

| Alert | Fires when |
|---|---|
| `BatchGatewayHighJobFailureRate` | More than 10% of jobs fail, for 10 minutes |
| `BatchGatewayExpiredJobsDetected` | More than 3% of jobs miss their deadline, for 10 minutes |
| `BatchGatewayHighQueueWait` | Jobs wait over 5 minutes to start (95th percentile), for 15 minutes |
| `BatchGatewayWorkersSaturated` | More than 90% of processor workers are busy, for 15 minutes |
| `BatchReconcilerErrors` | Crash recovery has errors |

These alerts describe the whole system. They don't name the job or the tenant.

---

## 13. Tenants and priority

> **Say it:** The tenant is whoever logged in, so every team only sees its own jobs. Users don't choose a priority. They choose a deadline, and the most urgent work goes first. The administrator decides that chat always goes before batch.

### Tenants

| Question | Answer |
|---|---|
| Where does the tenant come from? | The `X-MaaS-Username` header, set by the gateway after login. The name can be changed |
| What is separated? | Jobs, files and storage folders. Another tenant's job looks like it doesn't exist |
| Do tenants share GPUs fairly? | Only if you turn it on. See below |
| Can I limit a tenant? | Yes, at the gateway: a rate limit on the batch API |
| Can two tenants use the same model name for different models? | **Don't promise this in 3.6.** See the note below |

**About one model name for two tenants:** the setting for this is `routeKeyMethod: tenant`, with entries named `<tenant>/<model>`. In the 3.6 code, the first check looks for the plain model name, and doesn't find it when requests go through the dispatcher. I ran that check with this setting, and it refused the request with `model_not_found`. In 3.6 every request goes through the dispatcher, so give each tenant's model its own name instead.

**To share GPUs fairly between tenants**, change two settings together:

1. `processor.config.sendFairnessHeader: true` in Batch Gateway.
2. `fairnessPolicyRef: round-robin-fairness-policy` on the router's batch line.

With only one of them, nothing changes. This makes tenants take turns in the router. It doesn't make them take turns when jobs are picked up. There, the earliest deadline always wins.

### Priority has three levels

```mermaid
flowchart TB
    A["1. Which job starts first?<br/>Earliest deadline<br/>(created + completion_window)"] --> B["2. Which request is sent first?<br/>Earliest deadline in the queue"]
    B --> C["3. Who goes first at the GPU?<br/>Chat (0 or 100) before batch (-1)"]
```

- A job with `completion_window: "1h"` goes before one with `"24h"` that was created at the same time.
- There is no `priority` field in the API. The deadline is the priority.
- The third level comes from `inferenceObjective`, which is set **per model**, not per tenant.

**If they ask "can someone cheat with a short deadline?"** Yes, a tenant who always asks for 1 hour goes ahead of tenants who ask for 24 hours. A job that misses its deadline ends as `expired`, so a deadline that is too short has a cost. Rate limits at the gateway help too.

**If they ask for a quota per tenant in the dispatcher:** the quota gates need the tenant's name on each request, and the 3.6 processor doesn't add it there. Upstream added this in v1.1.0 (`tenantMetadataKey`). In 3.6, use rate limits at the gateway.
