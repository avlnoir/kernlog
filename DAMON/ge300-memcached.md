# DAMON age-aware merging on Memcached with cold-key revisits

Can an age-aware merge rule save memory when Memcached leaves some keys idle for minutes? The PADDR DAMON_RECLAIM comparison used a Linux v7.4-rc2-based baseline (`067c5c24cef2`) and a candidate (`31f95f31c9896`) with the first-pass rule described in the RFC. Both used 10–300 regions, a 5 ms sampling interval, a 100 ms aggregation interval, and a 120 s minimum age. [Merge RFC](https://lore.kernel.org/damon/20261130-damon-preserve-region-age-v1-1-8701093ad356@gmail.com/)

## Workload

Six batches ran Memcached 1.6.45 for 900 s per guest, with THP disabled and LZ4 zram. Each guest started with 768 MiB of prefilled values. A single synchronous client used a 90/10 GET/SET mix on one key range for 600 s, then switched to a previously idle range. Half the keys received no direct request during the timed run. Every batch included the candidate, its baseline, and two more copies of the baseline for an A/A comparison. Each guest had a distinct measured value-slab layout. The timed runs used no tracing.

## Results

The table gives the median paired change [observed minimum, maximum]. Memory is the time average of service RSS plus occupied zram. Throughput and P99 are percentages of the paired baseline in the stated window.

| Metric | Candidate vs baseline | Baseline vs baseline |
| --- | ---: | ---: |
| Memory, 900 s, MiB | −131.92 [−158.87, −105.82] | +0.28 [−20.97, +8.27] |
| Completed requests/s, 900 s | −0.22% [−0.62%, +0.33%] | −0.08% [−0.59%, +0.66%] |
| P99, 900 s | +0.43% [−2.20%, +6.01%] | +0.14% [−1.07%, +2.88%] |
| Completed requests/s, first revisit minute | −0.19% [−0.84%, +0.59%] | −0.06% [−0.98%, +0.50%] |
| P99, first revisit minute | +6.81% [+0.01%, +15.00%] | −0.12% [−0.94%, +1.61%] |
| Swap-in, 900 s, base pages | +288,201 [+250,170, +308,197] | +5,724 [−23,539, +31,709] |
| kdamond CPU, ms per monitoring second | +4.15 [+3.61, +4.88] | −0.36 [−0.96, +0.93] |

The medians of the individual baseline runs were 848.23 MiB, 133,007 requests/s, 10.512 µs P99, and 8.33 ms kdamond CPU per monitoring second. The 32 MiB memory target and the 2% throughput limit were met in all six pairs. Neither P99 window established the 5% limit.

The candidate adds 0 B per region. The timed runs did not count region checks or measure CPU per check. A separate instrumented 900 s pair recorded 31.41 million checks on the baseline and 38.42 million on the candidate. kdamond CPU rose from 8.30 to 11.81 ms per monitoring second and from 237.74 to 276.66 ns per check, including reclaim and counting. That pair gives a cost example for the instrumented workload.

## Limits

Reclaim and swap-in counters cover the whole guest. The experiment did not establish which keys occupied reclaimed pages. These measurements cover a single-threaded local service, one request at a time, with a staged switch between disjoint key ranges.
