# If the customer asks about llm-d-async

[Back to the overview](README.md) · [The 13 customer questions](01-customer-questions.md) · [More questions](02-more-questions.md)

## What is it?

> **Say it:** llm-d-async is the part that decides when to send. It takes requests from a queue, checks if the models have room, sends them, and puts the answers back. Batch Gateway uses it under the hood, and you can also use it alone.

```mermaid
flowchart LR
    A["Your app or<br/>Batch Gateway"] -->|"request message"| Q[("Request queue")]
    Q --> G{"Gate<br/>room left?"}
    G -->|"no"| Q
    G -->|"yes"| M["Merge policy<br/>who is next?"]
    M --> W["Workers"]
    W --> R["llm-d Router"] --> V["vLLM"]
    W -->|"answer"| RQ[("Answer queue")]
    RQ --> A
    W -->|"busy or error:<br/>try again later"| Q
```

It has other names. "Dispatcher", "async processor" and "llm-d-async" all mean the same part.

## Batch Gateway or llm-d-async?

> **Say it:** If people send files, use Batch Gateway. If an application sends messages one at a time and can wait, use llm-d-async.

| | Batch Gateway | llm-d-async alone |
|---|---|---|
| You send | A file | One message at a time |
| You talk to | A web API, like OpenAI's | A queue |
| You get back | An output file | An answer message |
| Job status and progress | Yes | No, only single requests |
| Login and tenants | Through your gateway | You control who can use the queue |
| Needs | PostgreSQL and S3 or a volume | Only a queue |
| Good for | Evaluations, dataset scoring, many teams | Event pipelines, background jobs in an app |

In OpenShift AI 3.6, Batch Gateway always includes llm-d-async, and the operator sets it up for you. I found no documented way to install llm-d-async alone in 3.6, so treat that as an upstream option.

## Which queues work?

| Queue | Status upstream | Notes |
|---|---|---|
| Redis or Valkey (`redis-sortedset`) | **Recommended for production** | Sorted by deadline, survives crashes |
| PostgreSQL (`sql`) | Experimental | No extra system to run |
| Google Pub/Sub (`gcp-pubsub`) | Available, and experimental with several dispatcher copies | For Google Cloud |
| Redis Pub/Sub (`redis-pubsub`) | Deprecated | Don't start with this one. In the 3.6-era Helm chart it is still what you get if you set nothing |

With Batch Gateway, only Redis or Valkey and PostgreSQL can be used.

## What does a message look like?

Request:

```json
{
  "id": "order-42",
  "created": 1798550400,
  "deadline": 1798554000,
  "payload": {
    "model": "llama-3",
    "messages": [{"role": "user", "content": "Summarize this order."}],
    "max_tokens": 100
  },
  "metadata": {"userid": "team-a"}
}
```

`id`, `deadline` and `payload` matter most. The deadline is required, and is in Unix seconds.

Answer:

```json
{"id": "order-42", "status_code": 200, "payload": "{\"choices\":[...]}"}
```

If there was no answer from the model, the message has an `error_code` instead:

| Code | Meaning |
|---|---|
| `DEADLINE_EXCEEDED` | It ran out of time |
| `CANCELLED` | Someone cancelled it |
| `GATE_DROPPED` | A gate refused it for good |
| `INFERENCE_ERROR` | The model server failed |
| `INVALID_REQUEST` | The request itself was wrong |

Go applications can use the ready-made producer library. It wraps the message in the format the queue expects. Applications in other languages have to add that wrapper themselves.

## What happens to one request?

```mermaid
flowchart TD
    A["Taken from the queue"] --> B{"Queue gate"}
    B -->|"go"| C["Waits for a worker"]
    B -->|"not now"| Q["Back to the queue"]
    C --> D{"Pool gate"}
    D -->|"go"| E["Sent to the router"]
    D -->|"wait"| D
    D -->|"not now"| Q
    E -->|"answer"| F["Answer queue"]
    E -->|"busy, 5xx"| G{"Time left?"}
    G -->|"yes"| Q
    G -->|"no"| H["Error message"]
```

## Common questions

### How are retries done?

Busy (429), server errors (5xx) and lost connections are retried with growing pauses until the deadline. If the router says how long to wait (`Retry-After`), the dispatcher respects it. Other errors go straight back as the answer.

### What decides the order?

Inside one queue, the earliest deadline goes first. Between queues, the [merge policy](01-customer-questions.md#10-merge-policy-and-lanes) decides.

### Can a request get lost?

With Redis or Valkey sorted sets and with PostgreSQL, a request stays in the queue's records until its answer is written. If the dispatcher crashes, the request comes back. It may run twice.

With the PostgreSQL queue in 3.6 there is one gap: reading an answer removes it. If the *processor* crashes right after reading and before saving, the answer is gone, and that request runs again. The Redis queue doesn't have this gap. For PostgreSQL, Batch Gateway closed it on the upstream main branch, after v1.1.0.

### How big should it be?

Start from the number of requests running at once:

```
workers = requests per second you want × seconds per request × 1.3
```

It uses little CPU and memory, because it mostly waits. In the upstream test, one H100 with an 8B model worked best with about 128 to 192 workers. The upstream chart starts with 64, and the 3.6 operator starts with **8**. See [question 9](01-customer-questions.md#9-measuring-and-speeding-up-batch).

### Can I run more than one dispatcher?

Not in 3.6, where the operator keeps it at one. The upstream main branch supports several with standalone Redis or Valkey, and calls it experimental with PostgreSQL and Google Pub/Sub. Careful: `local-max-concurrency` counts per copy, so 3 copies with a limit of 10 can send 30.

### Can I give each team a limit?

Yes. The `redis-quota` gate limits requests per minute, or requests at once, for each value of a field in `metadata` (by default `userid`). In `classifying` mode it doesn't block. It marks requests as within quota or over quota, and that mark chooses the [lane](01-customer-questions.md#10-merge-policy-and-lanes).

In 3.6, the Redis gates connect without a password, so they can't use a Redis that needs one. Upstream has since fixed this for gates that point at the queue's own Redis.

### Does it change the request?

No. The body is forwarded exactly as you sent it, unless you set up a transform, for example for audio files.

### How do I watch it?

| Question | Metric |
|---|---|
| Is work piling up? | `llm_d_async_async_broker_backlog` |
| Is the gate holding it back? | `llm_d_async_async_dispatch_budget`, where 0 is closed |
| Why was it held back? | `llm_d_async_async_gate_decisions_total`, by `reason` |
| Is the gate reading real numbers? | `llm_d_async_async_gate_metric_source_available`, where 0 means it is guessing |
| Are the workers full? | `llm_d_async_async_inflight_requests` ÷ `llm_d_async_async_pool_worker_limit` |
| Are deadlines missed? | `llm_d_async_async_exceeded_deadline_requests_total` |

The doubled `async_async` in the names is correct.

### Batch isn't moving. What do I check?

1. **Backlog is 0:** the requests never reached the queue. Look at the processor.
2. **Backlog grows and the budget is 0:** the gate is closed. Either the models are busy, or the gate can't read its metric. Check `gate_metric_source_available`.
3. **Backlog grows, budget is above 0, workers are full:** add workers.
4. **Backlog grows, budget is above 0, workers are idle:** `batchSize` × budget may round down to 0. Raise `batchSize`.
5. **Many retries:** the router is refusing requests. Look at its flow control and priorities.
