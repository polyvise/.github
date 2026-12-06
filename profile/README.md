Polyvise handles consensus and debate logic using search, RAG, and LLMs to argue pros and cons of any given topic.

Try it:\
[polyvise.ai](https://polyvise.ai) · [debatefrog.com](https://debatefrog.com)

### How the repos fit together

```mermaid
flowchart LR
    ai["polyvise-ai<br/>Next.js · polyvise.ai"] --> api
    frog["debatefrog<br/>Next.js · debatefrog.com"] --> api
    api["polyvise-api<br/>FastAPI engine · jobs, SSE, checkpoints"] --> llm["LLM + evidence providers"]
    core["polyvise-core<br/>TypeScript library on npm"] -. same contracts .- api
```

- **[polyvise-api](https://github.com/polyvise/polyvise-api)** is the engine. It runs debate, consensus and advisory runs as resumable background jobs.
- **[polyvise-ai](https://github.com/polyvise/polyvise-ai)** and **[debatefrog](https://github.com/polyvise/debatefrog)** are apps that call it over HTTP.
- **[polyvise-core](https://github.com/polyvise/polyvise-core)** is the original TypeScript library. The API is a wire-compatible Python port of it.
