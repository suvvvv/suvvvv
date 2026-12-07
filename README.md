# Suvarna Sanapathi

Software engineer in Bengaluru. I build AI agents, and tools that check whether they really work.

## taskvet

**[taskvet](https://github.com/suvvvv/taskvet)** finds coding-agent tasks where a wrong solution still gets full marks. It plants small bugs in the correct solution and checks whether the tests notice.

- **34 benchmark tasks checked:** in at least 7, a wrong solution passes every test. In one, code that says three kings beat a straight is scored as correct. [Read the study](https://github.com/suvvvv/taskvet/blob/main/studies/polyglot-python.md)
- **Terminal-Bench:** it led me to a bug in a task's reference solution ([report](https://github.com/harbor-framework/terminal-bench/issues/2954), open)
- **Try it:** `pip install taskvet`

If you build or test coding agents, I'd love to hear how you check your tasks. I can also check 5 of your Python tasks for free: [suvarnasanapathi2001@gmail.com](mailto:suvarnasanapathi2001@gmail.com)

## Open source

43 merged pull requests in other people's projects. Some of them:

| Project | What I fixed |
|---|---|
| [Hibernate ORM](https://github.com/hibernate/hibernate-orm/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (Java) | 7 fixes, including [queries that returned entities twice](https://github.com/hibernate/hibernate-orm/pull/14221) |
| [Supabase Auth](https://github.com/supabase/auth/pull/2807) (Go) | A crash when LinkedIn sign-in gives no email address |
| [NATS Server](https://github.com/nats-io/nats-server/pull/8968) (Go) | CPU use on Windows was never reported above 100%, even with several cores |
| [A2A Java SDK](https://github.com/a2aproject/a2a-java/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (AI agents) | 2 fixes, including [streaming on Quarkus 4](https://github.com/a2aproject/a2a-java/pull/1383) |
| [LangGraph4j](https://github.com/langgraph4j/langgraph4j/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (AI agents) | 2 fixes for removing values from an agent's state |
| [JBang](https://github.com/jbangdev/jbang/pull/2790) (Java) | Parallel downloads of the same file broke the cache |
| [react-admin](https://github.com/marmelab/react-admin/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (TypeScript) | 3 fixes, including [default filters being ignored](https://github.com/marmelab/react-admin/pull/11491) |
| [OneUptime](https://github.com/OneUptime/oneuptime/pulls?q=is%3Apr+author%3Asuvvvv+is%3Amerged) (TypeScript) | 23 pull requests, about 3,800 lines of unit tests |

[See all my pull requests](https://github.com/search?q=author%3Asuvvvv+is%3Apr+-user%3Asuvvvv&type=pullrequests)

## Other projects

- **[Proof of Forgetting](https://github.com/suvvvv/proof-of-forgetting)**: an AI agent that deletes a user's data on request and proves it's gone. [Live demo](https://proof-of-forgetting.onrender.com)
- **[Recourse](https://github.com/suvvvv/recourse)**: tells people whether a complaint against their bank is worth filing, using 499,201 public complaints. Top 100 at Google Cloud's Patchamomma 2026
- **[Cascade](https://github.com/suvvvv/cascade)**: a small programming language with built-in concurrency that compiles to JavaScript

## Contact

Open to software engineering roles, in Bengaluru or remote.

[LinkedIn](https://www.linkedin.com/in/suvarna-sanapathi-a08097190/) · [X](https://x.com/sanapathis1019) · [suvarnasanapathi2001@gmail.com](mailto:suvarnasanapathi2001@gmail.com)
