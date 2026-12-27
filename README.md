# Ali Jafari

**Senior Backend Engineer · C# & .NET · Open to relocation to Ireland**

I have 5+ years of experience building financial and accounting software at Chargoon. I work on APIs and database operations that accountants rely on, especially when they close the books at year-end.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/iamalijafari/)
[![Portfolio](https://img.shields.io/badge/Portfolio-374151?style=flat-square&logo=github&logoColor=white)](https://iamalijafari.github.io/)

## Engineering work at Chargoon

- **Account validation** — On one slow eight-segment test case, reusing account hierarchy calculations reduced stored procedure execution time from 27.9 seconds to approximately 345 milliseconds.
- **Year-end closing** — I batched database inserts in a transaction and parallelised independent CPU-intensive mapping. Closing entries were generated correctly on representative customer data without reproducing the timeout.

## Technical toolbox

<img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,docker,git&theme=light" alt="C#, .NET, PostgreSQL, Docker and Git" height="40" />

**Production:** C#, ASP.NET Core, SQL Server, Dapper, Docker, Git  
**Personal projects:** PostgreSQL, EF Core, RabbitMQ, Redis, OpenTelemetry

## Selected projects

| Project | Engineering focus | Stack |
| --- | --- | --- |
| [**Fold & Field**](https://github.com/iamalijafari/inventory-reservation-store) | Atomic stock reservation: one of ten concurrent requests succeeded, with zero stock remaining. A separate recovery test verified that a queued order completed after the RabbitMQ container was replaced. | ASP.NET Core · PostgreSQL · RabbitMQ |
| [**Distributed Store Lab**](https://github.com/iamalijafari/distributed-store-lab) | Five-service checkout demo with simulated payments, Saga compensation, transactional outbox/inbox and resilient HTTP. Local tests covered outages, duplicate requests and concurrent stock reservations; CI verified RabbitMQ redelivery. | .NET 10 · Dapper · PostgreSQL · RabbitMQ · Docker Compose |
| [**UrlShortener**](https://github.com/iamalijafari/UrlShortener) | Transactional outbox and idempotent analytics processing to prevent double-counting clicks. | ASP.NET Core · PostgreSQL · Redis · RabbitMQ |
| [**PlannerApp**](https://github.com/iamalijafari/PlannerApp) · [Live demo](https://plannerapp-web.onrender.com/) | Bilingual weekly planner connecting daily actions to long-term goals. Responsive redesign, hierarchical planning, and leaf-level progress reporting without double-counting. | ASP.NET Core · Next.js · TypeScript · PostgreSQL |
| [**TwinSight**](https://github.com/iamalijafari/TwinSight) · [Live demo](https://twinsight.pages.dev/) | Team-built prototype for exploring the impact of software changes. I coordinated BridgeX and contributed to documentation and presentation at Chargoon’s Pol innovation event. | JavaScript · HTML · CSS |

I’m currently exploring how event-driven .NET services handle retries, out-of-order messages and observability.
