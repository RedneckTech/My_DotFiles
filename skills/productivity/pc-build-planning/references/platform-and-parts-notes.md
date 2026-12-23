# Platform & Parts Notes (late 2026)

## Threadripper / HEDT platform matrix
- TR4 / X399 (Threadripper 1000/2000): 64 PCIe 3.0 lanes. Dead-end — no later-gen CPUs.
- sTRX4 / TRX40 (Threadripper 3000): 72 usable PCIe 4.0 lanes, 4-ch DDR4 UDIMM.
  Dead-end — AMD never brought Zen 3 here; 3990X (64C, Zen 2) is the ceiling.
- sWRX8 / WRX80 (Threadripper PRO 3000WX/5000WX): 128 PCIe 4.0 lanes, 8-ch
  DDR4 ECC RDIMM. The ONLY Threadripper platform with a delivered cross-gen
  upgrade path (3000WX Zen 2 -> 5000WX Zen 3, BIOS update). 7 x16 slots typical.
- sTR5 / TRX50 (Threadripper 7000/9000): 88 usable PCIe 5.0 lanes, 4-ch DDR5
  RDIMM. Current gen; non-Pro boards have fewer physical slots than WRX80.
- sTR5 / WRX90 (Threadripper PRO 7000/9000): 128 PCIe 5.0 lanes, 8-ch DDR5 RDIMM.
- "Cheap entry + upgrade path" only exists on WRX80 (start 12-16C 3000WX,
  grow to 64C 5995WX). TRX40 is cheaper but a dead end.

## AMD PSB vendor-lock
- Threadripper PRO and EPYC CPUs installed in Dell/Lenovo/HPE systems get a
  one-way PSB fuse; afterward they boot ONLY in that vendor's boards.
- On eBay this shows as "Lenovo P620 pull" / "locked to Lenovo" / a "lock ?"
  flag. A locked chip will not boot a retail board (e.g. ASRock Rack).
- Always require "unlocked" and seller confirmation. Cheap used Threadripper
  PRO chips are disproportionately vendor-locked.

## DDR4 is EOL — verify prices, don't assume cheap
- DDR4 UDIMM and RDIMM have both spiked (late 2026). 2x32GB DDR4-3600 UDIMM
  kits ~$500-630; 16GB DDR4-3200 ECC RDIMM ~$92-120/stick used, more new.
- Treat any remembered "DDR4 is cheap" as stale; always check current eBay +
  retailer prices before quoting.

## Optane as swap / SLOG
- Optane M10 16GB (MEMPEK1J016G): M.2 2280, PCIe 3.0 x2 NVMe, ~900 MB/s read
  but only ~145 MB/s sequential write, 8us read / 30us write latency,
  ~182 TBW. Works as plain NVMe on Linux (mdadm/LVM), no Intel driver needed.
- Great for swap / ZFS SLOG (4K random + low latency + endurance); the slow
  sequential write doesn't hurt random-IO workloads.
- To run 4x M.2 on one slot WITHOUT motherboard bifurcation, use an ASM2824
  PCIe switch card (Gen3 x8 upstream / 4x x4 downstream; Syba SI-PEX40157,
  GLOTRENDS ST560, RIITOP ~$50-180). Its x8 upstream exactly matches 4x Gen3
  x2 Optane M10. A bifurcation card (x4x4x4x4) is only needed if avoiding the
  switch chip's cost — and wastes lanes on x2 drives.
- To pool N swap devices into one pool with ZERO RAID overhead, use equal-
  priority swap devices (mkswap each + swapon -p <same>): the kernel stripes
  natively round-robin. Not mdadm/LVM; no XOR, no extra path. A PCIe switch
  card presents separate NVMe devices, so some pooling layer is still needed.
- "Hardware" NVMe RAID is a red herring for small builds: HighPoint cards do
  driver-assisted RAID, and true hardware NVMe RAID (Broadcom MegaRAID 9500)
  is $600-2000+.
- For a single-device swap/SLOG, a used Optane 900P AIC (280GB ~$100-150,
  480GB ~$150-250) beats a 4x M.2 M10/800P stripe on every metric (2500/2000
  MB/s, 550K/500K IOPS, <10us) with no switch card and no striping. Prefer it
  over the 4x M.2 carrier approach when raw speed matters; the 900P is HHHL
  AIC (PCIe 3.0 x4) or U.2, not M.2.
