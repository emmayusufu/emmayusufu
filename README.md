# Emmanuel Yusufu Kimaswa

Full-stack and platform engineer in Kampala, Uganda. I work mostly on backends, payments, and the Kubernetes and cloud infrastructure around them.

Right now I run [Outlyz](https://outlyz.com/), a multi-tenant SaaS for distribution businesses. It's live with paying water, LPG, and brewery keg distributors. I built the EFRIS tax-compliance integration with the Uganda Revenue Authority, an offline-first point of sale on event sourcing, and a deposit ledger that tracks every refillable container by serial number.

Before that I led a 9-engineer team at BPOSeats through a Vue and build-tooling migration, and I was the founding engineer at Afriven, where I ran the GKE platform, Terraform, and zero-trust networking. CKAD and JSNAD certified.

## Things I've built

- [tessera](https://github.com/emmayusufu/tessera) · a consent-gated remote access broker in Go, on the standard library with no dependencies. A consultant asks for access, an insider taps approve, a scoped and audited tunnel opens for the session. mTLS end to end, the relay never sees plaintext.
- [lumen](https://github.com/emmayusufu/lumen) · a self-hosted collaborative document editor with inline AI. Real-time editing on Yjs CRDTs, threaded comments, and a two-node LangGraph for the writer and editor passes.
- [horus](https://github.com/emmayusufu/horus) · an Electron app for debugging Kubernetes incidents across clusters. Root-cause analysis for crashes and scheduling failures, and a request tracer that follows traffic from ingress to pod.
- [chattr](https://github.com/emmayusufu/chattr) · multi-user video calls on a custom mediasoup SFU. Simulcast for adaptive quality, and end-to-end encrypted chat where the room key lives in the URL fragment so the server only sees ciphertext.
- [event-sourced-bank](https://github.com/emmayusufu/event-sourced-bank) · a CQRS and saga reference on Postgres, with a double-entry ledger and a health endpoint that proves the books balance.

## Open source

I send small fixes to tools I run in production. A few that merged:

- [Kubernetes](https://github.com/kubernetes/website/pull/56069) · fixed broken command examples in the task docs, including a wrong label key in the Debug Services guide that returned nothing.
- [OpenTelemetry JS](https://github.com/open-telemetry/opentelemetry-js/pull/6777) · corrected the CompressionAlgorithm import in the OTLP gRPC exporter example.
- [LangGraph.js](https://github.com/langchain-ai/langgraphjs/pull/2464) · added a missing reducer import to a state-management example.
- [NestJS](https://github.com/nestjs/docs.nestjs.com/pull/3442) · corrected a pipe class name in the file upload guide.
- [Better Auth](https://github.com/better-auth/better-auth/pull/9780) · clarified that organization-owned API keys still require a user.

## Stack

- Languages: TypeScript, Go, Python
- Backend: NestJS, Node.js, FastAPI, RabbitMQ
- Infrastructure: Kubernetes, GCP, AWS, Terraform, Docker, GitHub Actions, Ansible
- Data: PostgreSQL, Redis, MongoDB, Weaviate

## Reach me

Open to senior backend and platform engineering roles.

[kimaswaemma36@gmail.com](mailto:kimaswaemma36@gmail.com) · [LinkedIn](https://linkedin.com/in/kimaswa-emmanuel-yusufu) · [GitHub](https://github.com/emmayusufu)
