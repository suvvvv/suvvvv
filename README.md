# Suvarna Sanapathi

Software engineer in Bengaluru. I build AI agents, and taskvet, a tool that checks whether the tests behind AI benchmarks can tell a right answer from a wrong one.

## taskvet

**[taskvet](https://github.com/suvvvv/taskvet)** finds coding-agent tasks where a wrong solution still gets full marks. It plants small bugs in the correct solution and checks whether the tests notice.

- **9 public benchmarks with problems found and reported**, including Terminal-Bench, FrontierSWE v2, SkillsBench, FeatBench and Hugging Face's Repo2RLEnv. [See the findings](https://github.com/suvvvv/taskvet#what-it-has-found)
- **swe-task-bench:** after taskvet's audit, 4 saved AI attempts flipped from "resolved" to failed, and the maintainer [credits taskvet](https://github.com/Rashed-AlAmin/swe-task-bench#test-strength-audit-taskvet)
- **In CI:** swe-task-bench runs the [GitHub Action](https://github.com/marketplace/actions/taskvet) on every pull request that changes a task, and the checkhound prompt-injection benchmark fixed 9 weak tests from its reports
- **This week:** grader gaps reported with proof in [Microsoft's SWE-bench-Live](https://github.com/microsoft/SWE-bench-Live/issues/128), [SWE-smith](https://github.com/SWE-bench/SWE-smith/issues/260#issuecomment-7814580045), [Klavis Multi-step SWE](https://github.com/Klavis-AI/Multi-step-SWE/issues/4) and [Openbenchmarks](https://github.com/openbenchmarks-labs/OB-Code-WebSearch/issues/88)
- **Try it:** `pip install taskvet`, or the [GitHub Action](https://github.com/marketplace/actions/taskvet) on every task pull request

**[agent-eval-examples](https://github.com/suvvvv/agent-eval-examples)** applies the same idea to other agents: an ERP configuration, a video edit, feedback tagging and a team-digest agent. In each, realistic planted mistakes pass a shallow check and are caught by a real one, and planting them shows which checks the suite is missing.

If you build benchmark tasks or RL environments, I'd like to check some of yours: [suvarnasanapathi2001@gmail.com](mailto:suvarnasanapathi2001@gmail.com)

## Open source

60 merged pull requests in other people's projects. Some of them:

| Project | What I fixed |
|---|---|
| [Hibernate ORM](https://github.com/hibernate/hibernate-orm/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (Java) | 11 fixes, including [queries that returned entities twice](https://github.com/hibernate/hibernate-orm/pull/14221) |
| [SmallRye Reactive Messaging](https://github.com/smallrye/smallrye-reactive-messaging/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (Java) | 2 fixes in the RabbitMQ connector, including [custom failure strategies that stopped working in 5.0](https://github.com/smallrye/smallrye-reactive-messaging/pull/3667) |
| [JBang](https://github.com/jbangdev/jbang/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (Java) | 2 fixes, including [parallel downloads of the same file breaking the cache](https://github.com/jbangdev/jbang/pull/2790) |
| [Embabel](https://github.com/embabel/embabel-agent/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (AI agents, Java) | 2 fixes in the tool loop, including [tool calls skipped before a direct result](https://github.com/embabel/embabel-agent/pull/2310) |
| [A2A Java SDK](https://github.com/a2aproject/a2a-java/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (AI agents) | 2 fixes, including [streaming on Quarkus 4](https://github.com/a2aproject/a2a-java/pull/1383) |
| [LangGraph4j](https://github.com/langgraph4j/langgraph4j/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (AI agents) | 3 fixes to how an agent's state is updated |
| [Weaviate Java client](https://github.com/weaviate/java-client/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) | 2 fixes, including [search filters that were ignored](https://github.com/weaviate/java-client/pull/651) |
| [Supabase Auth](https://github.com/supabase/auth/pull/2807) (Go) | A crash when LinkedIn sign-in gives no email address |
| [NATS Server](https://github.com/nats-io/nats-server/pull/8968) (Go) | CPU use on Windows was never reported above 100%, even with several cores |
| [React Spectrum](https://github.com/adobe/react-spectrum/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (Adobe, TypeScript) | 2 fixes, including [a crash on triple-click in an empty token field](https://github.com/adobe/react-spectrum/pull/11119) |
| [react-admin](https://github.com/marmelab/react-admin/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (TypeScript) | 4 fixes, including [default filters being ignored](https://github.com/marmelab/react-admin/pull/11491) |
| [OneUptime](https://github.com/OneUptime/oneuptime/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (TypeScript) | 23 pull requests, about 3,800 lines of unit tests |

[See all my pull requests](https://github.com/search?q=author%3Asuvvvv+is%3Apr+-user%3Asuvvvv&type=pullrequests)

## Other projects

- **[Proof of Forgetting](https://github.com/suvvvv/proof-of-forgetting)**: an AI agent that deletes a user's data on request and proves it's gone. [Live demo](https://proof-of-forgetting.onrender.com)
- **[Recourse](https://github.com/suvvvv/recourse)**: tells people whether a complaint against their bank is worth filing, using 499,201 public complaints. Top 100 at Google Cloud's Patchamomma 2026
- **[Cascade](https://github.com/suvvvv/cascade)**: a small programming language with built-in concurrency that compiles to JavaScript

## Contact

Open to roles in AI evals, RL environments and agent infrastructure, remote or in Bengaluru.

[LinkedIn](https://www.linkedin.com/in/suvarna-sanapathi-a08097190/) · [X](https://x.com/sanapathis1019) · [suvarnasanapathi2001@gmail.com](mailto:suvarnasanapathi2001@gmail.com)
