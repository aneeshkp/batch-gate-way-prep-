# More questions to expect

[Back to the overview](README.md) · [The 13 customer questions](01-customer-questions.md) · [llm-d-async](03-llm-d-async.md)

These weren't on the original list, and customers are likely to ask them.

- [Product and support](#product-and-support)
- [Protecting chat](#protecting-chat)
- [Reliability](#reliability)
- [Using it](#using-it)
- [Running it](#running-it)
- [Questions I couldn't answer from the sources](#questions-i-couldnt-answer-from-the-sources)

---

## Product and support

### Is it generally available?

> **Say it:** Red Hat says the batch gateway operator is generally available in OpenShift AI 3.6.

That sentence is in Red Hat's [overview article](https://developers.redhat.com/articles/2026/12/08/batch-gateway-red-hat-openshift-ai-3-6). It covers the operator. It doesn't list which options are supported, such as PostgreSQL as the queue. Check the product documentation or the support team before you commit to a specific option.

### How is this different from calling the model in a loop?

> **Say it:** A script sends as fast as it can and competes with your users. Batch Gateway only uses what your users leave free, retries what fails, survives crashes, and gives you a record of every request.

| | A script in a loop | Batch Gateway |
|---|---|---|
| Effect on chat | Competes with it | Gives way to it |
| A crash halfway | Start again | Continues where it stopped |
| Busy errors | You write the retry code | Retried until the deadline |
| Many teams | Everyone writes their own | One API, separated by tenant |

### How is this different from OpenAI's Batch API?

> **Say it:** The API is the same, so your code barely changes. The difference is that the models, the data and the GPUs are yours.

Two small differences: the completion window can be any length, not only 24 hours, and there are no webhooks.

### We are on 3.5. What changes?

> **Say it:** 3.6 only sends requests through the dispatcher. If you used the direct mode in 3.5, finish your running batches first, then set it up again in the new mode.

- `dispatchMode: sync` is rejected.
- `globalInferenceGateway` is gone. List every model in `modelGateways`.
- `asyncConfig` is now required.
- Removed fields are dropped **without an error** when you apply the YAML. Read the resource back and compare.
- Job records must be in PostgreSQL. Records in Redis aren't moved for you.
- Finish running batches before the upgrade, because older ones can't be resumed.

Source: the operator's [migration guide](https://github.com/opendatahub-io/llm-d-batch-gateway-operator/blob/odh-v3.6.0/docs/async-default-migration.md).

---

## Protecting chat

### Will batch slow down my chat users?

> **Say it:** It is built not to, and there are three layers of protection. But the layers have to be set up, and we should prove it with your traffic.

```mermaid
flowchart LR
    B["Batch requests"] --> G["1. Gate<br/>is there room?"]
    G --> F["2. Router line<br/>chat goes first"]
    F --> E["3. Eviction (optional)<br/>stop running batch"]
    E --> V["GPU"]
    C["Chat"] --> F
```

Be honest about what remains. Batch requests that are already running share the GPU with chat until they finish, unless eviction is on. A gate also needs a few seconds to react.

### How do I prove it?

Measure chat's time to first token three ways: chat alone, chat with batch and no gate, and chat with batch and the gate. The upstream [benchmark tool](https://github.com/llm-d/llm-d-batch-gateway/tree/main/benchmarks) does this comparison.

---

## Reliability

### What if a pod crashes in the middle of a job?

> **Say it:** The job continues. Every finished answer is saved right away, so another processor picks up the job and only runs what is missing.

- A processor holds a 5-minute lease on each job and renews it while it works.
- If the processor disappears, the cleanup service puts the job back in line.
- If the dispatcher disappears, its requests go back to the queue and run again.
- Recovery isn't instant. It starts once the replacement processor is ready, and a general sweep also runs every 60 minutes by default.

### Can a request run twice?

> **Say it:** Yes, after a crash a request may run a second time. But each request appears only once in your output file.

The rule is "at least once" for running and "exactly once" in the result. It matters if a request has a side effect, such as calling a tool that sends an email. It also means token counts can be a little higher than the output file shows.

### What if a job doesn't finish within its window?

> **Say it:** It stops and is marked expired. You keep every answer that finished, and you can send the rest again.

### Is there a single point of failure?

| Part | More than one copy? |
|---|---|
| API server | Yes |
| Processor | Yes |
| Dispatcher | **One copy in 3.6.** If it restarts, sending pauses, and the requests stay in the queue |
| Cleanup service | Keep one |
| PostgreSQL, Redis, S3 | Your own high-availability setup |

---

## Using it

### Can one file use several models?

Yes, as long as each model is configured. All lines must use the same API path, so chat and embeddings need separate files.

### Can I cancel a job? Do I keep the answers?

Yes to both. Call `client.batches.cancel(batch_id)`. Finished answers are in the output file.

### Can I stream answers, or see them early?

No. Streaming isn't allowed in a batch, and the output file appears when the job ends. While it runs you can see the counts, updated about every 15 seconds.

### Does it support images and audio?

Requests are JSON, so an image inside a chat request works if the model accepts it. Audio transcription and image editing need extra setup, and that support came after 3.6, in upstream v1.1 and the operator's main branch.

### Is the output in the same order as the input?

Yes, but match by `custom_id` anyway. Failed lines can be in the error file instead.

### Do retries use my quota or my deadline?

A busy or server error (429 or 5xx) is retried with growing pauses until the job's deadline. Other errors, such as 400 or 403, aren't retried.

---

## Running it

### How long is my data kept?

| Data | Default in 3.6 |
|---|---|
| Uploaded and output files | 90 days |
| Job events | 30 days |
| Requests and answers in the queue | Removed as they are processed |

A user can choose a shorter time for the output with `output_expires_after`, from 1 hour to 30 days. In 3.6, setting `defaultOutputExpirationSeconds` to 0 doesn't turn expiry off.

### Is data encrypted when stored?

> **Say it:** Batch Gateway relies on your storage for that. Turn on encryption in S3, in the database, and in Redis if you use it.

I found no encryption of stored data inside Batch Gateway itself.

### How many database connections does it use?

With the PostgreSQL queue, each processor opens up to 8 connections for the queue and each dispatcher up to 32. The API server, processors and cleanup service also open their own pools for job records. Add them all up, and stay below the database's `max_connections`.

### Do I need Redis?

No. PostgreSQL can be the queue. If you prefer Redis, Valkey works the same way and has an open source (BSD) license. Recent Redis versions use other licenses.

### Can I charge teams for what they use?

Partly. Each output line has its own token usage, so you can add it up per job and per team. The Prometheus token metrics are per model and leave out the tenant on purpose. There is no built-in bill.

### Which dashboards come with it?

Grafana dashboards for the API server, processor, cleanup service and dispatcher. They are off by default (`grafana.enabled: true`). Tracing with OpenTelemetry is available too.

### Does it work with Models as a Service?

There is a design for it, and it is explained in [this walkthrough](https://aneeshkp.github.io/maas-explainer/). That page lists open questions about how the two pass headers to each other, so test it before you promise it.

---

## Questions I couldn't answer from the sources

If one of these comes up, say you will follow up.

| Question | What I found |
|---|---|
| Is PostgreSQL as the queue fully supported in 3.6? | Red Hat's articles offer it. Upstream calls it experimental. No support level is stated |
| Is a setup across two clusters supported? | The settings allow it. No document covers it |
| How fast will it be with our model? | No published Batch Gateway results. Only the llm-d-async numbers in [question 9](01-customer-questions.md#9-measuring-and-speeding-up-batch) |
| Does it work without internet access? | Not covered in what I read |
| What will the next release include? | The main branches show the direction, but not a promise or a date |

## Questions to ask the customer

1. Which version do you run: OpenShift AI (and which release), or upstream llm-d?
2. Does the same model serve chat and batch, or do they have separate GPUs?
3. How many requests per job, how long are the answers, and when must they be ready?
4. Is flow control on in your router today?
5. Do you have PostgreSQL and S3 already? Do you run Redis or Valkey?
6. How do users log in today, and how many teams will share this?
7. Can the dispatcher read your Prometheus without a token?
