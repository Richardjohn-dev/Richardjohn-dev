# Richard John

**Software Engineer · C# / .NET · API Integrations · SaaS · Background Processing**

Chiang Mai, Thailand (UTC+7) · [LinkedIn](https://www.linkedin.com/in/richard-john-6b788760/) · [ProspectHello](https://prospecthello.com/)

I specialise in building integration-heavy applications, automating business workflows and developing reliable backend systems, with experience across the full stack.

## Featured commercial project

### [RDrive DataBridge](https://rdrive.io/en/products/rdrive-data-bridge)

As the sole developer, I independently designed, architected and developed RDrive DataBridge over three years, evolving it from a single Aconex integration into a configurable, multi-provider integration platform for the construction industry.

- Integrated Aconex, Autodesk Construction Cloud, Asite and Azure Blob Storage.
- Developed configurable document transfers, metadata mappings and dynamic folder structures.
- Implemented scheduled synchronisation, credential health checks and token rotation.
- Built background processing infrastructure supporting concurrent and sequential workloads.
- Developed the administration and configuration interface using Vue.js.

**Technologies:** C#, ASP.NET Core, Entity Framework Core, SQL Server, Hangfire, SignalR and Vue.js.

#### An interesting engineering challenge

Concurrent synchronisations sharing authentication credentials could invalidate each other's tokens and introduce database conflicts.

I built a queue management system around Hangfire that allowed independent integrations to run in parallel whilst processing tasks belonging to the same integration sequentially.

I've published a [simplified implementation of this scheduling mechanism](https://github.com/Richardjohn-dev/Task-Management-Vue-CSharp) using sample data.

## Open-source projects

| Project | Description |
| --- | --- |
| [Task Orchestration](https://github.com/Richardjohn-dev/Task-Management-Vue-CSharp) | Parallel and sequential background processing using C# and Vue 3. |
| [Authentication Starter](https://github.com/Richardjohn-dev/DotnetCoreNuxtStarterTemplate) | ASP.NET Core and Nuxt 3 authentication with HTTP-only cookies, refresh token rotation and role-based access. |

## Independent products

I developed a reusable SaaS framework using .NET, PostgreSQL, Entity Framework Core, Nuxt 3 and TypeScript, incorporating authentication, subscription billing, payment webhooks, reconciliation and credit-based usage.

- **RefineBridge** — Automated scheduled Outscraper searches and synchronised results with GoHighLevel.
- **[ProspectHello](https://prospecthello.com/)** — A prospect discovery and lead management platform incorporating website analysis, DataForSEO integration and CSV exports.

## Technologies

- **Backend:** C#, .NET, ASP.NET Core, Entity Framework Core
- **Frontend:** Vue.js, Nuxt, TypeScript, JavaScript
- **Databases:** PostgreSQL, SQL Server
- **Integration & infrastructure:** REST APIs, Webhooks, Hangfire, SignalR
