# Ali Jafari

**Senior Backend Engineer · C# & .NET · Open to relocation to Ireland**

I have 5+ years of experience building financial and accounting software at Chargoon. I work on APIs and database operations that accountants rely on, especially when they close the books at year-end.

[LinkedIn](https://www.linkedin.com/in/iamalijafari/) · [Portfolio](https://iamalijafari.github.io/)

## Engineering work at Chargoon

- **Account validation** — I reduced response time from about 12 seconds to under one second by changing how the application cached account data.
- **Year-end closing** — I batched database inserts and parallelised CPU-intensive mapping so customers with large datasets could generate closing and profit-and-loss entries without manual database support.

I work primarily with C#, ASP.NET Core, SQL Server, Dapper, Docker and Git.

## Selected projects

| Project | Engineering focus |
| --- | --- |
| [Fold & Field](https://github.com/iamalijafari/inventory-reservation-store) | Reserving stock atomically in PostgreSQL from an ASP.NET Core storefront: one of ten concurrent requests succeeded, with zero stock remaining. A separate RabbitMQ recovery test verified that a queued order completed after the broker container was replaced. |
| [UrlShortener](https://github.com/iamalijafari/UrlShortener) | Recording clicks and outbox events in one PostgreSQL transaction, then processing analytics through RabbitMQ without counting duplicate events twice. |
| [PlannerApp](https://github.com/iamalijafari/PlannerApp) · [Live demo](https://plannerapp-web.onrender.com/) | Calculating progress from the lowest-level plans to avoid double-counting parent goals in a bilingual ASP.NET Core and Next.js app. |
| [TwinSight](https://github.com/iamalijafari/TwinSight) · [Live demo](https://twinsight.pages.dev/) | A prototype I built with the BridgeX team at Chargoon’s Pol innovation event to help teams identify dependencies and risks before changing software. |

I’m currently exploring how event-driven .NET services handle retries, out-of-order messages and observability.
