# Using access samples to choose DAMON split points

Both prototypes were tested on Linux v7.4-rc2-based `067c5c24cef2`. They
used the address and outcome of recent access checks to choose where to split
an existing region, adding 16 B per region (64 to 80 B). [DAMON design](https://docs.kernel.org/mm/damon/design.html)

## When the change runs

The first prototype changed only the cut inside a region already chosen for
partial splitting. With the default 1,000-region limit, that branch needs
501–999 regions at split time. The SQLite, Memcached and BFS runs reached
none of those decisions in 187 complete baseline VADDR windows. At 24–48
regions, the Memcached control changed 186 of 301 eligible cuts. A second
prototype used a simpler scoring rule and also changed the first cut in full
splits. At the default limit it changed cuts in all three workloads, in both
VADDR and PADDR STAT, across a 72-boot census.

## What it found

The FVADDR tests sampled every 5 ms and published every 100 ms. A result
needed two consecutive maps with at least half intersection over union
against independent per-page truth. Misses counted as 1 s in the mean.
Alongside wall time, the tests compared maps that both arms could have
published within the same cumulative number of checks.

- With partial splits at 24–48 regions, fixed hot islands were confirmed in
  5/12 baseline and 9/12 candidate trials. The paired mean confirmation gain
  at a common check budget was 168 ms [−2, +297]. Both arms had 0/12 false
  alarms on the cold no-change background. On the hot background, the raw
  counts were 0/12 and 1/12, with zero in either arm among the three pairs
  that passed the pre-event stability check. The delay and false-alarm
  criteria remained unresolved.
- With full splits at 10–1,000 regions, both arms found 12/12 fixed hot
  islands. Mean confirmation was 412 to 346 ms at a common check budget,
  a paired gain of 66 ms [25, 107]. Checks through 1 s were 5,904 to 5,924
  on average (+20 [−332, +388]). Both arms missed all 35 ms pulses and
  recorded 0/12 false alarms on the cold no-change background. The hot
  background rarely qualified, leaving cold-hole detection unresolved.

## Cost and reclaim

Each prototype ran in 37 SQLite pairs with monitoring only. The table shows
median paired changes and 95% intervals for four million queries.

| Metric | Partial splits at 24–48 regions | Full splits at 10–1,000 regions |
|---|---:|---:|
| Checks per second | +0.36% [−0.26%, +0.94%] | −2.57% [−5.77%, +0.66%] |
| kdamond CPU per monitoring second | −1.44% [−3.77%, +1.49%] | −1.57% [−4.41%, −0.13%] |
| kdamond CPU per check | −2.36% [−3.23%, +1.14%] | +1.19% [−1.80%, +3.95%] |
| Query wall time | −0.12% [−1.30%, +0.43%] | +0.26% [−0.57%, +0.63%] |

With pageout enabled, six fresh SQLite query streams per comparison gave
end-of-run RSS differences of −0.20 MiB [−1.63, +0.60] for partial splits and
+0.31 MiB [−0.41, +4.46] for full splits versus their respective baselines.
In a separate PADDR DAMON_RECLAIM test, the full-split prototype missed
the memory-saving criterion in all four synthetic workload and cold-age
combinations. The 220–280 s mean of workload RSS plus zram usage changed by
−4.6 to +27.3 MiB across the four paired medians. Three combinations ran on
battery power and one on AC. The formal PADDR reclaim runs had no check
counts or CPU-per-check measurements. With reclaim included, the paired
change in kdamond CPU per second ranged from −4.2% to +22.6% across
combination medians. Application memory savings remain unproven.
