Our current RWA attribution isn't great—how did you improve it?

<b>Keywords:</b> Netting-set distortion · Shapley rebuild · Exact reconciliation
---
<b>1. Netting-set distortion</b>
Previously, we summed the RWA of new, expired, and existing trades directly. <span style="color: #D97706;"><b>While</b></span> that's easy to explain, it's misleading <span style="color: #D97706;"><b>because</b></span> <span style="color: #2563EB;"><b>SA-CCR</b></span> computes exposure at the <span style="color: #2563EB;"><b>netting-set level</b></span> and allocates RWA back down. <span style="color: #D97706;"><b>So</b></span> a new or expiring trade shifts the allocation for existing trades, making them look like they moved when nothing actually happened to them.

<b>2. Shapley rebuild</b>
To fix that, we first <span style="color: #2563EB;"><b>isolate genuine desk activity</b></span> from data issues like MPoR shifts, missing netting, or direction flips. <span style="color: #D97706;"><b>Then</b></span> we run a <span style="color: #2563EB;"><b>sequential netting-set rebuild</b></span> from last month's baseline, switching one driver on at a time while keeping <span style="color: #2563EB;"><b>PFE multiplier</b></span> and collateral mechanics intact. <span style="color: #D97706;"><b>Because</b></span> driver interactions are non-linear, fixed ordering creates bias, <span style="color: #D97706;"><b>so</b></span> we use the <span style="color: #2563EB;"><b>Shapley method</b></span> to average marginal impacts across all orderings.

<b>3. Exact reconciliation</b>
Finally, we map each driver's Shapley share of total <span style="color: #2563EB;"><b>EAD</b></span> change proportionally onto the overall RWA move. That makes the attribution <span style="color: #2563EB;"><b>strictly additive</b></span> and reconciles cleanly to total RWA, with no unexplained residual from allocation shifts.