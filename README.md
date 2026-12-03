# Suvarna Sanapathi

Backend and AI engineer in Bengaluru. I build AI agents that act on real systems safely, and I contribute to open source.

## Open source

- **[Hibernate ORM](https://github.com/hibernate/hibernate-orm/pulls?q=is%3Apr+author%3Asuvvvv)** (Java): four fixes merged by the project lead: second-level cache hits skipping `Interceptor#instantiate` ([#14217](https://github.com/hibernate/hibernate-orm/pull/14217)), `@MappedSuperclass` queries returning entities twice ([#14221](https://github.com/hibernate/hibernate-orm/pull/14221)), a crash in `treat()` queries on element collections ([#14223](https://github.com/hibernate/hibernate-orm/pull/14223)) and `@OneToMany` collections mapped by an `@Any` ignoring the discriminator values of the owner's subclasses ([#14236](https://github.com/hibernate/hibernate-orm/pull/14236)); a fix for database snapshots of embeddables and `@Any` attributes is in review.
- **[Supabase Auth](https://github.com/supabase/auth/pulls?q=is%3Apr+author%3Asuvvvv)** (Go): fixed a crash in LinkedIn OIDC sign-in ([#2807](https://github.com/supabase/auth/pull/2807), merged), plus fixes for OTP verification, WebAuthn, MFA and OIDC in review.
- **[Elasticsearch Java client](https://github.com/elastic/elasticsearch-java/pulls?q=is%3Apr+author%3Asuvvvv)** (Java): fixed `BulkIngester.flush()` blocking forever when several threads flush while the only request slot is busy, a lost wake-up between waiting threads ([#1416](https://github.com/elastic/elasticsearch-java/pull/1416), in review).
- **[Embabel](https://github.com/embabel/embabel-agent/pulls?q=is%3Apr+author%3Asuvvvv)** (Kotlin/Java, AI agents): fixed parallel tool calls ignoring the agent's "stop on unknown tool" policy, which let a model burn LLM calls on tools that don't exist, and streamed tool calls being skipped after a direct-return tool.
- **[LangGraph4j](https://github.com/langgraph4j/langgraph4j/pulls?q=is%3Apr+author%3Asuvvvv)** (Java, AI agents): fixed parallel graph branches crashing, and losing state removals, when a streaming node also removes a key.
- **[A2A Java SDK](https://github.com/a2aproject/a2a-java/pulls?q=is%3Apr+author%3Asuvvvv)** (Java, Linux Foundation agent-to-agent protocol): made streaming work on Quarkus 4 / Vert.x 5. **[SmallRye Reactive Messaging](https://github.com/smallrye/smallrye-reactive-messaging/pulls?q=is%3Apr+author%3Asuvvvv)** (Java, Red Hat): fixed a RabbitMQ 5.0 regression that bound queues the app was told not to touch.
- **[NATS Server](https://github.com/nats-io/nats-server/pulls?q=is%3Apr+author%3Asuvvvv)** (Go): fixed the CPU usage that `/varz` reports on Windows being capped at 100% on multi-core machines ([#8968](https://github.com/nats-io/nats-server/pull/8968), merged).
- **[JBang](https://github.com/jbangdev/jbang/pulls?q=is%3Apr+author%3Asuvvvv)** (Java): made concurrent downloads of the same URL safe, so parallel JBang processes, for example in CI, no longer break the download cache ([#2790](https://github.com/jbangdev/jbang/pull/2790), merged; tested on macOS and Windows), and fixed `--enable-preview` for native images.
- **[React Spectrum](https://github.com/adobe/react-spectrum/pulls?q=is%3Apr+author%3Asuvvvv)** (TypeScript, React): fixed TokenField throwing, or hanging the page, on triple click when the selection is outside the field, and NumberField saving a stale value when a field is disabled while it has focus.
- **[react-admin](https://github.com/marmelab/react-admin/pulls?q=is%3Apr+author%3Asuvvvv)** (React, TypeScript): fixed list default filters being ignored when the URL has unrelated query parameters ([#11491](https://github.com/marmelab/react-admin/pull/11491), merged), and `fetchJson` sending form and file uploads as JSON ([#11497](https://github.com/marmelab/react-admin/pull/11497), merged).
- **[ZITADEL](https://github.com/zitadel/zitadel/pulls?q=is%3Apr+author%3Asuvvvv)** (Next.js): fixed how screen readers announce the sign-up page's authentication method choice and the account switcher on the login pages.
- **[Testcontainers](https://github.com/testcontainers/testcontainers-java/pulls?q=is%3Apr+author%3Asuvvvv)** (Java): made the HTTP startup check use the first exposed port instead of a random one, and fixed the Databend and Timeplus containers not waiting for the database to be ready.
- **[Metabase](https://github.com/metabase/metabase/pulls?q=is%3Apr+author%3Asuvvvv)** (Clojure): serialization fixes, so exports keep entities whose names start with a dot, work on Windows, can be imported when they carry large custom images, and keep column names like "metric" in visualization settings.
- **[OneUptime](https://github.com/OneUptime/oneuptime/pulls?q=is%3Apr+author%3Asuvvvv)** (TypeScript): 23 merged pull requests adding about 3,800 lines of unit tests to the open-source observability platform.
- **[clojure-lsp](https://github.com/clojure-lsp/clojure-lsp/pulls?q=is%3Apr+author%3Asuvvvv)** (Clojure): fixes for the inline-symbol refactoring crashing on destructured bindings, renaming a `deftype` garbling the code, and destructure-keys binding two keys to the same local.
- **[reitit](https://github.com/metosin/reitit/pulls?q=is%3Apr+author%3Asuvvvv)** (Clojure): fixed the Pedestal integration so reitit's router replaces Pedestal's instead of the wrong interceptor ([#814](https://github.com/metosin/reitit/pull/814), merged).
- **[Malli](https://github.com/metosin/malli/pulls?q=is%3Apr+author%3Asuvvvv)** (Clojure): fixed functions with keyword arguments (`& {:keys [...]}`) failing schema validation when called without them.

[All my pull requests to other projects →](https://github.com/search?q=author%3Asuvvvv+is%3Apr+-user%3Asuvvvv&type=pullrequests)

## Work

Software Engineer 2 at Vedantu, where I went from intern in 2022:

- **Cortex**: an AI agent system for on-call engineers, with per-user permissions, human approval before production changes, an audit log and evals. It cut incident triage from 45 minutes to 7.
- **Anton**: developer automation across 40+ microservices, with webhook de-duplication and retries. It saves about 40 engineer-hours a week.
- Backend services in Java/Spring Boot and Python/FastAPI, and front ends in Next.js and React Native.

## Projects

- **[Proof of Forgetting](https://github.com/suvvvv/proof-of-forgetting)**: an AI agent that deletes a user's data on request, blocks prompt injection on the way out, and proves the deletion. [Live demo](https://proof-of-forgetting.onrender.com).
- **[Recourse](https://github.com/suvvvv/recourse)**: tells consumers whether a complaint against their bank is worth filing, from 499,201 CFPB complaints, with BigQuery and Gemini agents. Top 100 at Google Cloud's Patchamomma 2026.
- **[ProofGap AI](https://github.com/suvvvv/proofgap-ai)**: an incident-evidence planner for manufacturing, built for AI Builder Cup 2026.
- **[Cascade](https://github.com/suvvvv/cascade)**: a workflow-first programming language with built-in concurrency that compiles to JavaScript.

## Stack

Go · Python · Java · Spring Boot · TypeScript · React · Next.js · Clojure · PostgreSQL · MongoDB · Redis · Kafka · Kubernetes · AWS · GCP · LLM agents and evals

## Contact

[LinkedIn](https://www.linkedin.com/in/suvarna-sanapathi-a08097190/) · suvarnasanapathi2001@gmail.com
