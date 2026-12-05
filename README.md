# Abdul Haseeb

Lead Full Stack & AI Engineer at EPAM Systems. Building products since 2016, working remotely from Lahore, Pakistan.

I lead a team of 4 on a React, Next.js, NestJS and PostgreSQL platform with 50,000+ active users, and I still write a good part of the code. For the last two years most of my work has been AI: LLM and vision pipelines that read messy documents, tool-calling agents and MCP servers on AWS, and the evals and tracing that make them safe to ship. I also lead the team's React Native apps.

### Results we measured on client work

- Document AI: field accuracy from about 78% to 94% on a 400-document labelled set, and manual data entry cut about in half.
- Ops copilot: failed tool calls from about 9% to under 2% after schema validation and clearer tool descriptions.
- Platform: API response time down 35%, deploy time down 40%, production incidents down 20%.
- React Native: cold start on mid-range Android from about 4 s to 2.2 s, and crash-free sessions from 98.7% to 99.6%.

### Code on this account

Client code from EPAM and NorthBay is under NDA, so it isn't here. These are small demos I wrote from scratch, each with tests and CI:

- [doc-extract-eval](https://github.com/byte-haseeb/doc-extract-eval): invoice extraction with plain-code arithmetic checks and a field-accuracy gate in CI (92.9% from the extractor alone, 97.6% with the checks, on a synthetic labelled set).
- [mcp-approval-server](https://github.com/byte-haseeb/mcp-approval-server): MCP tool server in TypeScript where reads are free and every write waits for a named person to approve it, with an audit log.
- [rn-offline-queue](https://github.com/byte-haseeb/rn-offline-queue): offline-first request queue for React Native (saved first, sent in order, retried with backoff, idempotency keys) plus RTL helpers.
- [go-worker-pool](https://github.com/byte-haseeb/go-worker-pool): bounded worker pool in Go with retries, backoff and a clean shutdown, race-tested in CI.
- [feed-live](https://github.com/byte-haseeb/feed-live): live like and comment counters in Go, batched into one store write every 200ms and pushed to watchers over WebSocket.

My [portfolio](https://abdulhaseeb-dev.netlify.app) walks through six client projects with redrawn screens, and I'm happy to do a live coding session or a short test task.

### Stack

TypeScript, Node.js, NestJS, React, Next.js, React Native, Go, Python<br>
PostgreSQL, Redis, Kafka, GraphQL<br>
AWS (Bedrock, Lambda, Step Functions), Docker, Kubernetes, Terraform<br>
LangGraph, RAG, MCP · Claude Code, Cursor

### Contact

[Portfolio](https://abdulhaseeb-dev.netlify.app) · [LinkedIn](https://www.linkedin.com/in/abdulhaseeb779/) · [Email](mailto:abdulhaseeb73701@gmail.com) · [Book a call](https://calendly.com/abdulhaseeb73701/30min)
