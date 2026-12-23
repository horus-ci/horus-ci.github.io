---
layout: post
title: "Moving the UM equipment: shutdown on Monday 11 January 2027"
date: 2026-12-20
author: "Shawn McKee for the OSiRIS and HORUS projects"
categories: [news]
tags: [news, osiris, horus, service-status, maintenance]
---
{% include JB/setup %}

On **Monday 11 January 2027, from 1:00 p.m. Eastern,** we will shut down the University of Michigan equipment for OSiRIS and HORUS. On **Tuesday 12 January** movers take it out of the MACC data center to room 2268 of the Homer Neal Laboratory on the Ann Arbor campus. HORUS and OSiRIS storage keep running at MSU and WSU throughout, but the UM endpoints are offline until the UM equipment is reconnected, which may not be until late January. We intend to continue best-effort operation of both OSiRIS and HORUS from the new location.

<!--excerpt-->

*Updated 23 December 2026: the dates are confirmed, and the UM endpoints may stay offline until late January. Updated 20 December 2026: HORUS keeps running at MSU and WSU during the move; only the UM compute nodes stop.*

**Timeline**

- **Until 11 January:** a maintenance reservation is in place on the four UM compute nodes. From about 8 January, jobs that could not finish by 1:00 p.m. on 11 January will not start on them; they can still run on the MSU and WSU nodes.
- **Monday 11 January, from 1:00 p.m.:** we shut down the UM equipment over the afternoon. Scheduling pauses for a few minutes when the Slurm scheduler hands over to MSU; running jobs are not affected.
- **Tuesday 12 January:** the movers take the equipment to 2268 Homer Neal Lab.
- **After the move:** the UM equipment comes back once the campus network connects it in its new room. Campus networking has a change freeze from 8 to 20 January, so this may not happen until late January. We will post here when the UM endpoints are back.

**What to expect while UM is away**

- **HORUS keeps running at MSU and WSU.** Since 20 December the Slurm scheduler also runs at MSU and WSU, so only the four UM compute nodes are off. All partitions stay open: `lc` and `lm` lose a third of their nodes and `lg` is not affected, so queues may be longer than usual. Scheduling pauses again for a few minutes when UM is back.
- **Job history** (`sacct` and `sreport`) is unavailable while UM is away, because the accounting database stays at UM. It catches up when UM is back.
- **OSiRIS storage should stay available.** Your data has copies at MSU and WSU, so CephFS and S3 keep working while the UM equipment is away, though they may be slower than usual.
- **UM endpoints are unavailable:**
  - The UM S3 endpoint `rgw-um.osris.org` and the UM transfer and login host `um-xfer01.osris.org`. Use the MSU or WSU endpoints instead (`rgw-msu.osris.org`, `rgw-wsu.osris.org`, `msu-xfer01.osris.org` or `wsu-xfer01.osris.org`).
  - If you use `rgw.osris.org`, some connections may fail while UM is away; the MSU and WSU names above are not affected.
  - The UM Globus endpoints.
  - The OSiRIS wiki, `wiki.osris.org`.
- **Other short interruptions are possible** while we restart the equipment and check it in its new location.

**What to do**

- You can keep submitting HORUS jobs during the move: log in to `msu-xfer01.osris.org` or `wsu-xfer01.osris.org`, or use Open OnDemand, instead of `um-xfer01.osris.org`.
- If you use the UM S3 or transfer endpoints, switch to the MSU or WSU ones before 1:00 p.m. on 11 January.
- As always with best-effort service, keep your own copy of any data you can't afford to lose.

**After the move**

OSiRIS and HORUS continue on a best-effort basis from the new location. There is still no guaranteed availability or response time, and support continues by email: horus-help@umich.edu. If you have a deadline in January that depends on HORUS or on the UM endpoints, please tell us at horus-help@umich.edu.

This post updates our [November 2026 status]({% post_url 2026-11-09-service-update-february-2027 %}), which said the move might happen in February 2027.

Thank you,
Shawn McKee for the OSiRIS and HORUS projects
