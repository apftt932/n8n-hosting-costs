# Cheap n8n hosting: what a self-hosted n8n server really costs, which plan is actually enough, and where the $1.99 tier runs out (full plan table)

Self-hosted n8n costs whatever your server costs, and nothing else. The Community Edition is free to download and run, so the monthly bill is a VPS bill. BageVM's pricing page starts at **$1.99** for 1 vCPU / 1 GB and reaches **$10.99** for 4 vCPU / 8 GB in Los Angeles, with a Hong Kong lineup running $2.99 to $15.99 for the same four configurations.

Most people running real automations end up in the middle of that range, not at the bottom. Below is the full plan table, the execution math that explains why self-hosting undercuts n8n Cloud so sharply, the point where a 1 GB box stops being usable, and the prepay trap that makes some "cheap" hosts more expensive in year two.

> **Short version:** for anything you depend on, the smallest BageVM plan worth deploying is **MEDIUM in Los Angeles: 2 vCPU, 4 GB RAM, 30 GB SSD, 5 TB transfer, $5.99**. It matches the "light workflows" sizing that VPS hosts publish for n8n, and it costs less than a quarter of n8n Cloud's entry tier. 👉 [See BageVM's current plan prices and locations](https://www.bagevm.com/aff.php?aff=71)

## BageVM's current plans: four sizes, two locations

BageVM sells plain server resources, bundled into one price per plan: vCPU, RAM, SSD storage and monthly transfer. The pricing page currently shows two locations, Los Angeles and Hong Kong, with four plans in each. It does not advertise an n8n template or managed n8n, so you deploy n8n yourself, typically with Docker.

| Plan | vCPU / RAM / SSD | Transfer | Price | Order |
| --- | --- | --- | --- | --- |
| Los Angeles · TINY | 1 vCPU / 1 GB / 10 GB SSD | 1 TB | $1.99 | [Order TINY in LA](https://www.bagevm.com/aff.php?aff=71) |
| Los Angeles · STARTER | 2 vCPU / 2 GB / 20 GB SSD | 2 TB | $3.99 | [Order STARTER in LA](https://www.bagevm.com/aff.php?aff=71) |
| Los Angeles · MEDIUM | 2 vCPU / 4 GB / 30 GB SSD | 5 TB | $5.99 | [Order MEDIUM in LA](https://www.bagevm.com/aff.php?aff=71) |
| Los Angeles · LARGE | 4 vCPU / 8 GB / 50 GB SSD | 10 TB | $10.99 | [Order LARGE in LA](https://www.bagevm.com/aff.php?aff=71) |
| Hong Kong · TINY | 1 vCPU / 1 GB / 10 GB SSD | 1 TB | $2.99 | [Order TINY in HK](https://www.bagevm.com/aff.php?aff=71) |
| Hong Kong · STARTER | 2 vCPU / 2 GB / 20 GB SSD | 2 TB | $5.99 | [Order STARTER in HK](https://www.bagevm.com/aff.php?aff=71) |
| Hong Kong · MEDIUM | 2 vCPU / 4 GB / 30 GB SSD | 5 TB | $8.99 | [Order MEDIUM in HK](https://www.bagevm.com/aff.php?aff=71) |
| Hong Kong · LARGE | 4 vCPU / 8 GB / 50 GB SSD | 10 TB | $15.99 | [Order LARGE in HK](https://www.bagevm.com/aff.php?aff=71) |

Three things to check before you pay, because the pricing page doesn't answer them:

- **Billing term and renewal price.** The page lists a flat price per plan and carries its own disclaimer that prices may not be updated in time after adjustments. A third-party stock tracker displays the same figures as monthly rates, but the official page doesn't state the term, so confirm it in the cart.
- **Refund window.** Not shown on the pricing page.
- **Location.** Los Angeles is roughly 40% cheaper than Hong Kong for identical specs. Hong Kong only makes sense if your other services sit in Asia and round-trip latency matters to your workflows.

Third-party stock trackers also list BageVM nodes in Germany, Salt Lake City, Singapore, Tokyo and London from around $2.99, with slightly different storage and transfer allocations than the main pricing table. Those aren't on the page above, so treat them as options to ask about rather than certainties.

## Why the software side costs nothing

n8n's Community Edition is free to download and run. There is no license fee, no per-workflow charge and no platform-imposed execution cap. What you pay for is the server: CPU, RAM and storage. That's the entire cost model difference between self-hosting and a SaaS automation tool.

The practical consequence: adding a twentieth workflow costs $0. Adding a workflow that fires every minute costs $0 too, right up until the box runs out of memory. At that point you buy a bigger plan rather than a bigger subscription.

On integrations, published figures vary by how they're counted. Hosts quote anywhere from 400+ built-in integrations to roughly 1,900 available nodes, and one vendor page lists both 9,500+ and 10,000+ templates in different sections. For planning purposes, assume the built-in library covers mainstream apps and the HTTP Request node covers everything else with a REST API.

## The execution math that decides whether "cheap" matters

A single workflow that triggers every five minutes runs 8,640 times a month. n8n Cloud's Starter plan, as quoted on third-party comparison pages, includes 2,500 executions at roughly $24/month. One timer-based workflow alone exceeds that quota by 3.5×.

That's the whole argument in one number. Polling a inbox, checking an order feed, or syncing a CRM every five minutes is ordinary automation work, and it's the kind of load per-execution billing punishes hardest. On a $5.99 VPS the same schedule costs $5.99, whether it runs 8,640 times or 86,400.

Worth knowing: execution count isn't the same as CPU load. A thousand lightweight webhook calls may use less CPU than fifty workflows doing PDF parsing or embedding generation. If your workflows are heavy on AI nodes, RAG pipelines or large file transforms, size the plan by CPU and RAM, not by how many runs you expect.

## Which plan actually runs n8n

n8n runs on Node.js with a database behind it, PostgreSQL for anything serious. The sizing guidance published by VPS hosts maps cleanly onto BageVM's four tiers: light workflows on 2 vCPU / 4 GB, moderate workloads on 4 vCPU / 8 GB, heavy production on 8 vCPU / 16 GB or above.

- **TINY (1 GB, $1.99):** one box has to hold the OS, Node, n8n and a database at once. Use it to try n8n, follow a tutorial, see whether it fits your problem. Don't put a workflow there that you'd miss.
- **STARTER (2 GB, $3.99):** workable for a few scheduled workflows on SQLite, with no room for parallel jobs or a separate database process.
- **MEDIUM (2 vCPU / 4 GB, $5.99 in LA):** the entry point for production. This is the configuration hosts recommend for light workloads, and it's the smallest plan where n8n plus PostgreSQL plus a reverse proxy all fit without constant swapping.
- **LARGE (4 vCPU / 8 GB, $10.99 in LA):** moderate workloads, and the tier where queue mode becomes realistic. Queue mode splits n8n into a main instance plus workers with Redis in between, which is how you scale throughput without changing a single workflow. It needs RAM to spare, which is exactly what the 8 GB tier provides. One host quotes queue-mode setups handling up to 220 executions per second, though that's a vendor figure under ideal conditions.

👉 [Check the Los Angeles MEDIUM plan, the one most small teams should start on](https://www.bagevm.com/aff.php?aff=71)

## What the cheap price leaves out

Support covers the server, not your workflows. Hostinger states plainly that its support scope ends at the VPS environment and that it does not troubleshoot internal n8n workflows, configuration or custom code. OVHcloud points n8n application questions to the n8n community and official documentation. Expect the same boundary at any host in this price band, including BageVM.

That leaves you responsible for OS updates, n8n version upgrades, the domain and SSL certificate, database backups and monitoring. None of it is hard, and all of it is unglamorous work that surfaces at the worst possible moment. Docker and Docker Compose make upgrades and rollbacks manageable, which is why they're the recommended install path.

The honest test: if a broken workflow at 2am would leave you without a plan, either keep a snapshot you can restore or pay for a managed n8n host. The gap between $5.99 and a managed plan is partly the price of not being on call.

## How BageVM compares with other cheap n8n hosts

These are the verified entry prices from providers that publish n8n-specific hosting pages. Competitor specs and prices only, no endorsements.

| Provider | Plan | Specs | Price |
| --- | --- | --- | --- |
| BageVM | MEDIUM (Los Angeles) | 2 vCPU / 4 GB / 30 GB SSD / 5 TB | $5.99 |
| OVHcloud | VPS-1 | 2 vCores / 4 GB / 40 GB NVMe / unlimited traffic | from $4.54 |
| Bluehost | n8n VPS Standard | 2 vCPU / 4 GB / 80 GB SSD | from $4.69 |
| Hostinger | entry KVM plan | 2 vCPU / 8 GB / 100 GB NVMe | $6.49 |

Read that table with the caveats attached to each number:

**OVHcloud's $4.54** buys less storage than BageVM at a lower hourly-equivalent price, and includes a daily backup of the previous 24 hours plus anti-DDoS across all VPS plans, with n8n pre-installed on many of them. On a pure entry-level comparison it's the stronger offer for someone who wants n8n already running.

**Bluehost's $4.69** includes one-click n8n deployment across five data center locations and a fixed flat rate up to $25.99 at the top end. Its "best VPS" award comes from a benchmarking program that providers pay to join, so weigh the hardware claims and skip the badge.

**Hostinger's $6.49** is the one that needs a second look. That rate reflects a 24-month prepaid term, billed upfront at $155.76, and it renews at **$11.99/month** for the same term. Its other tiers follow the same pattern: $12.99 renews at $28.99, $25.99 renews at $49.99. A 30-day money-back guarantee is the main exit.

**BageVM's position** is the cheapest absolute entry at $1.99, the largest transfer allowances in this group (5 TB on a $5.99 plan), and a Hong Kong node that the others in this table don't offer. The trade-off is that you install n8n yourself and there's no published n8n template to lean on.

👉 [Compare BageVM's Hong Kong and Los Angeles pricing side by side](https://www.bagevm.com/aff.php?aff=71)

## Questions worth answering before you order

**Can I run n8n on the $1.99 plan?** You can install it, and it may hold one small workflow. Node, n8n and a database on 1 GB is a tight fit, so treat that tier as a trial run rather than a home for anything you rely on.

**Who updates n8n?** You do. Self-hosting means you own the version, the upgrade schedule and the rollback plan. Keep a snapshot before major version jumps.

**Where does my data sit?** On the server in whichever location you pick, Los Angeles or Hong Kong. Workflow definitions, credentials and execution history all live in your database on that machine, which is the reason many teams self-host in the first place. Pick the location with your data residency rules in mind, not just the price.

**Is a managed n8n host a better deal?** If you never want to touch a terminal, yes, and the extra $10–20 a month is buying someone else's on-call time. If you're comfortable with Docker, the savings across a year are substantial.

## Which plan to pick

Match the plan to the workload, not to the biggest discount.

- **Trying n8n out, one or two simple workflows:** Los Angeles TINY at $1.99. Accept that you'll outgrow it in a week.
- **A handful of production workflows, webhooks and scheduled jobs:** Los Angeles MEDIUM at $5.99. This is the sweet spot for solo developers and small teams.
- **AI workflows, RAG pipelines, parallel jobs, or plans to run queue mode:** Los Angeles LARGE at $10.99 gives you 4 vCPU and 8 GB, which is the same money Hostinger charges for its entry plan before the prepay discount is stripped away.
- **Services hosted in Asia:** Hong Kong starts at $2.99, though identical specs cost roughly 40% more than in Los Angeles.

Before you pay, confirm two things the pricing page doesn't spell out: the billing term with its renewal price, and the refund window. Those two numbers decide what year two actually costs, and they matter more than the headline figure that got you to the checkout page.

👉 [Start with BageVM's current pricing page](https://www.bagevm.com/aff.php?aff=71)
