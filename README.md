# llm-d Batch Gateway: customer Q&A prep

A guide for presenting llm-d Batch Gateway. Every question starts with a **Say it** answer you can read out loud. The detail under it is for follow-up questions.

| File | What is in it |
|---|---|
| [1. Customer questions](01-customer-questions.md) | The 13 main questions, with examples and diagrams |
| [2. More questions to expect](02-more-questions.md) | Support status, crashes, duplicates, limits, upgrades, data retention and more |
| [3. llm-d-async](03-llm-d-async.md) | What to say if the customer asks about the dispatcher on its own |

**Checked on December 29, 2026** against the source code and docs listed at the bottom of this page.

## The one-minute version

> Your GPUs are sized for the busiest hour, so they sit partly idle the rest of the day. Batch Gateway fills that idle time with work that can wait, like scoring, summarizing or evaluating a large dataset.
>
> Your team uploads a file of requests and gets a file of answers back, through the same API that OpenAI uses for batches. Behind it, a dispatcher checks whether the models have room before it sends each request. When chat traffic picks up, batch slows down. When chat goes quiet, batch speeds up.

## The picture

```mermaid
flowchart LR
    U["Your app<br/>OpenAI SDK or curl"] -->|"upload file,<br/>create batch"| API["Batch API server"]
    API --> PG[("PostgreSQL<br/>job records")]
    API --> S3[("S3 or shared volume<br/>input and output files")]
    PG --> P["Batch processor<br/>splits the file"]
    S3 --> P
    P -->|"one message<br/>per request"| Q[("Request queue<br/>PostgreSQL, Redis<br/>or Valkey")]
    Q --> D["Dispatcher<br/>llm-d-async"]
    D -->|"only when<br/>there is room"| R["llm-d Router"]
    C["Chat users"] --> R
    R --> V["vLLM pods<br/>on GPUs"]
    M["Load metrics"] -.->|"room left?"| D
    V -.-> M
```

## Short answers to all 13

| # | Question | Short answer |
|---|---|---|
| 1 | [Security, TLS, gateway, clusters](01-customer-questions.md#1-security-tls-gateways-and-clusters) | A gateway in front must check who the user is. TLS is available on every hop but is **off by default inside the cluster**. You can use your existing gateway. The models can be in another cluster by configuration, but I found no documented or tested setup for it. |
| 2 | [Input size and examples](01-customer-questions.md#2-input-size-and-examples) | One JSONL file, up to 50,000 requests and 200 MiB by default. |
| 3 | [No flow control](01-customer-questions.md#3-what-happens-without-flow-control) | Batch still runs, but chat loses its protection in the router, and one of the gates silently stops working. |
| 4 | [Storage](01-customer-questions.md#4-what-storage-is-needed) | PostgreSQL always. Files go in S3 or a shared volume. The queue is PostgreSQL, Redis or Valkey. |
| 5 | [What is in PostgreSQL](01-customer-questions.md#5-what-is-stored-in-postgresql) | Batch Gateway keeps job records, not prompts. The llm-d-async queue holds prompts and answers for a short time. |
| 6 | [Queue config and gates](01-customer-questions.md#6-queue-configuration-and-gates) | One queue per model. 13 gate types in OpenShift AI 3.6, 15 in today's upstream code. |
| 7 | [Which metrics](01-customer-questions.md#7-which-metrics-the-prometheus-gates-use) | Both. Mostly llm-d Router metrics, which are themselves built from vLLM metrics. |
| 8 | [Budget and saturation](01-customer-questions.md#8-budget-and-saturation-in-customer-words) | Saturation is how full the models are. Budget is how much room is left for batch. |
| 9 | [Performance](01-customer-questions.md#9-measuring-and-speeding-up-batch) | Requests per second = workers ÷ seconds per request. The default of 8 workers is low. |
| 10 | [Merge policy and lanes](01-customer-questions.md#10-merge-policy-and-lanes) | It decides which queue goes next. **Lanes can't be set through the OpenShift AI 3.6 operator.** |
| 11 | [Different flow control](01-customer-questions.md#11-flow-control-settings-for-batch) | Same router, plus one extra low-priority band for batch. |
| 12 | [Failed jobs](01-customer-questions.md#12-how-you-know-a-job-failed) | There is no email or webhook. You check the job status, and Prometheus alerts cover the overall picture. |
| 13 | [Tenants and priority](01-customer-questions.md#13-tenants-and-priority) | Tenant comes from the login. Priority comes from the deadline and from the router, not from the user. |

## Know these before you present

These are the answers most likely to surprise a customer.

1. **"Completed" does not mean every request worked.** A batch with failed lines still ends as `completed`. Always show `request_counts.failed`.
2. **An error answer can be in the output file.** If the model server answered with an HTTP error, that line goes in the *output* file. The error file holds requests that never got an HTTP answer. Check `response.status_code` on each line.
3. **Three settings can leave batch with no limit.** They are a queue with no gate, a misspelled gate name, and `prometheus-saturation` when the router's flow control is off. None of them raises an error.
4. **The default speed is low.** The 3.6 operator starts with 8 workers, and each queue pulls at most 10 requests per second.
5. **The tenant header is trusted.** In 3.6 the API server believes whatever tenant name it receives, and uses `default` when there is none. Only the authenticating gateway should be able to reach it.
6. **PostgreSQL as the queue is marked experimental upstream.** Red Hat's 3.6 articles offer it as a queue choice and don't state a support level for it. Check the product documentation before you promise it.
7. **3.6 can't query OpenShift's built-in monitoring for gates.** The dispatcher can't send a login token to Prometheus in 3.6, so gates need a Prometheus endpoint that doesn't ask for one. The upstream code has since added this.
8. **Don't promise two tenants the same model name.** The 3.6 setting for it (`routeKeyMethod: tenant`) refused requests when I ran the code. See [question 13](01-customer-questions.md#13-tenants-and-priority).

## Two versions, two sets of answers

Ask early which one the customer runs. Several answers depend on it.

| | Red Hat OpenShift AI 3.6 | Upstream llm-d |
|---|---|---|
| Installed with | An operator and one `LLMBatchGateway` resource | Helm charts |
| How requests are sent | Always through llm-d-async | Directly by default (`sync`), or through llm-d-async (`async`) |
| Dispatcher copies | 1 (`replicas` is accepted but ignored) | More than one from the current main branch, with Redis or Valkey queues |
| File storage | S3 or a shared volume | S3, shared volume or Google Cloud Storage |
| Merge policy and lanes | Not exposed by the operator | Configurable |
| Gate types | 13 | 14 in v1.1.0, 15 on main |
| Missing tenant name | Request runs as tenant `default` | Rejected with 401 (since v1.1.0) |
| Network policy for the API | Create it yourself | Optional in the chart (since v1.1.0) |

Unless a line says otherwise, the YAML in this guide is for OpenShift AI 3.6.

## Visual explainers to share

- [Batch Gateway, explained](https://aneeshkp.github.io/llm-d-batch-gateway-explainer/)
- [llm-d Router, explained](https://aneeshkp.github.io/llm-d-router-explainer/)
- [Picking a router setup](https://aneeshkp.github.io/llm-d-scheduling-explainer/)
- [Queues and storage](https://aneeshkp.github.io/Transport-LLM-explainer-/)
- [Models as a Service, explained](https://aneeshkp.github.io/maas-explainer/)

## Sources

| Source | Version read |
|---|---|
| [llm-d-batch-gateway](https://github.com/llm-d/llm-d-batch-gateway) | main `688580e`, tag `v1.1.0` |
| [llm-d-async](https://github.com/llm-d/llm-d-async) | main `a91c9e3`, tag `v1.1.0` |
| [llm-d-router](https://github.com/llm-d/llm-d-router) | main `6d80b37`, tag `v1.0.0` (the version in OpenShift AI 3.6) |
| [llm-d](https://github.com/llm-d/llm-d) docs | main `829de3fc` |
| [llm-d-batch-gateway-operator](https://github.com/opendatahub-io/llm-d-batch-gateway-operator) | tag `odh-v3.6.0` |
| [opendatahub-io/batch-gateway](https://github.com/opendatahub-io/batch-gateway) and [opendatahub-io/llm-d-async](https://github.com/opendatahub-io/llm-d-async) | tag `odh-v3.6.0` |
| Red Hat Developer articles | [Overview](https://developers.redhat.com/articles/2026/12/08/batch-gateway-red-hat-openshift-ai-3-6), [Protecting chat latency](https://developers.redhat.com/articles/2026/12/10/prevent-batch-latency-degradation-red-hat-openshift-ai-gpus), [Sizing and security](https://developers.redhat.com/articles/2026/12/16/sizing-and-securing-batch-gateway-red-hat-openshift-ai) |

The 3.6 facts come from the public Open Data Hub `odh-v3.6.0` tags and Red Hat's articles. The shipped product can differ, so the [OpenShift AI 3.6 documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.6) has the final word. 

**What was tested:** the two full `LLMBatchGateway` examples pass the 3.6 operator's schema and its own validation code. The router example loads in router v1.0.0. The gate numbers in question 8 come from running the 3.6 gate code. **Nothing here was tested on a live cluster.**
