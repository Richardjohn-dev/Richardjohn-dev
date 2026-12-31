# Richard John

**Software engineer · C# / .NET · API integrations and background processing**

Chiang Mai, Thailand (UTC+7) · [LinkedIn](https://www.linkedin.com/in/richard-john-6b788760/) · [ProspectHello](https://prospecthello.com/)

I build software that moves data between systems, from the screens people use to configure a workflow to the background jobs that run it.

## Explore the code

| Project | What to look for |
| --- | --- |
| [Task orchestration](https://github.com/Richardjohn-dev/Task-Management-Vue-CSharp) · C# and Vue 3 | How to run independent groups of jobs in parallel while keeping each group in order. |
| [Authentication starter](https://github.com/Richardjohn-dev/DotnetCoreNuxtStarterTemplate) · ASP.NET Core and Nuxt 3 | How sign-in works across the browser and API, including HTTP-only cookies, refresh token rotation and role-based access. |

## The problem behind the queue

As the sole developer of **RDrive DataBridge**, I took a single Aconex upload workflow and expanded it to support Azure Blob Storage, Asite and Autodesk Construction Cloud.

Two simultaneous syncs could refresh the same credentials and invalidate a token mid-transfer. I built a scheduler around Hangfire that queued work by integration. Jobs sharing an integration took turns, while unrelated transfers could keep running. The task orchestration project above demonstrates that scheduling decision with sample data.

## Independent products

I built a reusable SaaS framework with .NET, PostgreSQL, Nuxt and TypeScript. It handles billing, payment reconciliation and usage credits.

- **RefineBridge** scheduled Outscraper searches and sent the results to GoHighLevel.
- **[ProspectHello](https://prospecthello.com/)** helps people find businesses, assess their websites and organise leads for outreach.
