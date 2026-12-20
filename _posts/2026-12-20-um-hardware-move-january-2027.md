---
layout: post
title: "Moving the UM equipment, from about 12 January 2027"
date: 2026-12-20
author: "Shawn McKee for the OSiRIS and HORUS projects"
categories: [news]
tags: [news, osiris, horus, service-status, maintenance]
---
{% include JB/setup %}

On or about **Tuesday 12 January 2027** we will shut down the University of Michigan equipment for OSiRIS and HORUS and move it out of the MACC data center into room 2268 of the Homer Neal Laboratory on the Ann Arbor campus. We intend to continue best-effort operation of both OSiRIS and HORUS from there. Expect some service interruptions during the move.

<!--excerpt-->

*Updated 20 December 2026: HORUS now keeps running at MSU and WSU during the move; only the UM compute nodes stop.*

**What to expect**

- **HORUS keeps running at MSU and WSU.** Since 20 December the Slurm scheduler also runs at MSU and WSU, so only the four UM compute nodes are off during the move. All partitions stay open: `lc` and `lm` lose a third of their nodes and `lg` is not affected, so queues may be longer than usual. Scheduling pauses for a few minutes when the scheduler hands over at the start and at the end of the move; running jobs are not affected. In the days before the shutdown, jobs that could not finish in time will not start on the UM nodes.
- **Job history** (`sacct` and `sreport`) is unavailable while UM is away, because the accounting database stays at UM. It catches up when UM is back.
- **OSiRIS storage should stay available.** Your data has copies at MSU and WSU, so CephFS and S3 keep working while the UM equipment is away, though they may be slower than usual.
- **UM endpoints are unavailable during the move:**
  - The UM S3 endpoint `rgw-um.osris.org` and the UM transfer and login host `um-xfer01.osris.org`. Use the MSU or WSU endpoints instead (`rgw-msu.osris.org`, `rgw-wsu.osris.org`, `msu-xfer01.osris.org` or `wsu-xfer01.osris.org`).
  - If you use `rgw.osris.org`, some connections may fail while UM is away; the MSU and WSU names above are not affected.
  - The UM Globus endpoints.
- **Other short interruptions are possible** while we restart the equipment and check it in its new location.

We will post the exact dates here once they are confirmed, and again when the move is complete.

**What to do**

- You can keep submitting HORUS jobs during the move: log in to `msu-xfer01.osris.org` or `wsu-xfer01.osris.org`, or use Open OnDemand, instead of `um-xfer01.osris.org`.
- If you use the UM S3 or transfer endpoints, switch to the MSU or WSU ones for the move.
- As always with best-effort service, keep your own copy of any data you can't afford to lose.

**After the move**

OSiRIS and HORUS continue on a best-effort basis from the new location. There is still no guaranteed availability or response time, and support continues by email: horus-help@umich.edu. If you have a deadline around mid-January that depends on HORUS, please tell us at horus-help@umich.edu.

This post updates our [November 2026 status]({% post_url 2026-11-09-service-update-february-2027 %}), which said the move might happen in February 2027.

Thank you,
Shawn McKee for the OSiRIS and HORUS projects
