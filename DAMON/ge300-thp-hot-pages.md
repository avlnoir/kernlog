# DAMON pageout of recently accessed pages at a hot–warm boundary

Can age-aware merging lead to pageout of recently accessed memory on a large anonymous folio? The PADDR comparison used Linux `067c5c24cef2` and the candidate `31f95f31c9896`, both based on v7.4-rc2, with 10–300 regions and a 120 s minimum age. [Merge RFC](https://lore.kernel.org/damon/20261130-damon-preserve-region-age-v1-1-8701093ad356@gmail.com/)

## Observed events

Six batches compared both versions with THP set to `always` and `never` in separate 600 s KVM guests. A worker repeatedly read a 128 MiB hot range at 4 KiB granularity and stopped visiting the neighbouring 256 MiB warm range at 120 s. A timestamped record of the worker’s scans was independent of DAMON’s access estimates.

With the candidate and THP `always`, kdamond installed three ordinary swap PTEs for the last 4 KiB page of the hot range in two guests. All three installations were on 2 MiB folios and matched a later worker restore by address space, virtual address and swap entry. One restore covered 512 PTEs, of which only one was in the hot range. Two restore paths reported `VM_FAULT_MAJOR`. The other three arms had zero confirmed hot-page events in the observed windows. One matched event remained when the two arms were compared at nearly the same cumulative number of checks, at different elapsed times.

## Cost in the traced runs

Each entry is the median of six paired candidate-minus-baseline differences [observed minimum, maximum]. CPU includes reclaim and instrumentation. The merge rule adds 0 B per region and both builds carry 96 B of diagnostic counters per DAMON context.

| Metric over 600 s | THP always | THP never |
| --- | ---: | ---: |
| Actual region checks, millions | +4.724 [+1.049, +5.601] | +7.912 [+2.213, +8.826] |
| DAMOS bytes reclaimed, MiB | +176.00 [+70.81, +320.86] | +104.69 [+97.61, +192.65] |
| kdamond CPU, ms per monitoring second | +4.266 [+0.183, +5.291] | +6.744 [+1.202, +8.886] |
| kdamond CPU, ns per region check | −147.1 [−253.3, −112.0] | −123.2 [−291.7, −93.2] |
| Hot-range scan P99, ms | −0.061 [−6.441, +0.434] | +0.323 [−8.157, +7.059] |

## Boundary follow-up

Two further batches used THP `always` and compared PMD-aligned and 4 KiB-offset hot ranges. No hot-range swap PTE was installed or restored in any of the eight 600 s runs, across 559 observed pageout calls. A positive control linked each stage from the pageout region through folio selection, unmap, PTE installation and worker restore. Across the four same-layout comparisons the candidate made 3.46–5.87 million more region checks, reclaimed 208.80–466.60 MiB more according to DAMOS, and used 2.141–5.636 ms more kdamond CPU per monitoring second. CPU per check fell by 169.19–340.50 ns and scan P99 differences ranged from −1.460 to +5.585 ms.

The first experiment establishes three concrete events under the tested conditions. The follow-up could not distinguish a pageout region that already covered a hot page from a folio-wide action that extended beyond the region. The effect of alignment, comparative event rates, actual folio release, backend I/O, and production application impact remain unmeasured or unresolved.
