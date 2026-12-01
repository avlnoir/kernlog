# Using major-fault feedback to gate DAMOS pageout

A userspace controller on Linux v7.4-rc2-based `067c5c24cef2` read the
target process's major-fault counter every quota period. It passed the rate
to a DAMOS `user_input` goal with the `temporal` tuner. Below 40,000
faults/s the configured limit was 4 MiB/200 ms. At or above the threshold the
effective quota was zero. This used the existing VADDR cold-page selection
and added 0 B of per-region state. [DAMON sysfs usage](https://docs.kernel.org/admin-guide/mm/damon/usage.html)

In a KVM diagnostic, the effective quota and cumulative pageout advice were
zero at 79,461 faults/s. After the rate dropped to 38,113 faults/s, the
next readback showed 4 MiB of effective quota and 4 MiB of advice. A
1 fault/s threshold kept both at zero in a separate control. Advice counts
the virtual address ranges passed to pageout, which can include the same
page more than once.

## SQLite results

Six fresh query streams each ran twice on stock fixed-quota pageout and
once each on monitoring only, stock feedback, and fixed quota and feedback
with the 16 B split-point prototype. The 36 KVM boots used pressured
512 MiB guests. Each run issued two million point queries, switching
from a hot set to full-table random access, then to a different hot set.

| Metric | Stock fixed → stock feedback (arm medians) | Median paired change [range] |
|---|---:|---:|
| Pageout advice | 32 → 4 MiB | −25.12 MiB [−28.00, −20.00] |
| Actual checks | 14,137 → 14,297 | +175 [−74, +1,779] |
| kdamond CPU per query second | 7.74 → 4.69 ms/s | −37.86% [−39.37%, −17.04%] |
| kdamond CPU per check | 892 → 550 ns | −37.52% [−38.50%, −18.09%] |
| Combined CPU per query second | 7.74 → 5.85 ms/s | −18.30% [−26.75%, −9.71%] |
| Major faults | 92,103 → 94,747 | +3,350 [+800, +4,206] |
| Final RSS | 128.60 → 128.55 MiB | +0.21 MiB [−2.90, +1.38] |
| Query wall time | 1,634 → 1,666 ms | +2.23% [+0.13%, +10.70%] |

Combined CPU includes kdamond and the controller, which used a median
1.93 ms per run. The stock repeat differed from the first stock arm by
−1.84% to +1.78% in query wall time. With the 16 B prototype, feedback
again reduced advice and combined CPU versus its own fixed-quota arm
(−24 MiB and −24.57% CPU per query second, both paired medians). The fault
and wall-time ranges in that comparison crossed zero. Compared with stock
fixed quota, the 16 B feedback arm had more major faults in all six pairs.

The controller gated the quota in the diagnostic. In the holdout, stock
feedback reduced combined CPU in every pair, with more major faults and
longer query times in all six pairs. The final RSS difference varied in
direction. The experiment counted process-wide major faults without
attributing individual faults to a DAMOS action.
