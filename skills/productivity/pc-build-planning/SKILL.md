---
name: pc-build-planning
description: Use when planning PC builds/upgrades (parts/lanes/price).
version: 1.0.0
author: Nous Research
license: MIT
metadata:
  hermes:
    tags: [pc, hardware, build, upgrade, pcie, parts]
    category: productivity
---

# PC Build & Upgrade Planning

Advise on PC hardware — adding cards, upgrading CPU/RAM/GPU, or planning a
new system. Ground every answer in the machine's real hardware and the
current market, never in remembered specs or prices.

## When to Use

- User asks about PC hardware upgrades, new builds, part compatibility,
  PCIe lanes/slots, or part pricing/sourcing.
- A parts list or build plan is being assembled across sessions.

## Procedure

1. Inspect the live machine first. Get the actual GPU, PCIe topology, RAM
   layout, and board/BIOS from `system-admin`'s hardware-inspection
   reference. Never answer "can I add X / will X fit" from the user's
   description alone.
2. For PCIe-constrained builds, tally lanes per device AND count physical
   slots. Slots are the binding constraint more often than lanes: every
   card needs a slot, a thick GPU eats 2-3 slot positions, and a 4x M.2
   add-in card needs a full x16 slot with x4x4x4x4 bifurcation (BIOS).
3. Check RAM compatibility three ways: type (UDIMM = consumer; RDIMM =
   server/workstation such as WRX80 and TRX50), speed (must match the
   platform max — AM4/WRX80 = DDR4-3200, TRX50 = DDR5 RDIMM), and channels
   populated (filling fewer than the platform's channels halves bandwidth).
4. Verify the platform's upgrade path before recommending a cheap entry.
   Do not assume a socket gets future CPUs — check it (see references).
5. Research CURRENT prices, new AND used, every time. Do not quote
   remembered prices; EOL hardware (DDR4 especially) has spiked hard.
6. When the user is building a parts list, keep it in their build doc and
   update it as decisions land.

## Always-on pitfalls

- Physical slot count > lane count is the usual real limit in multi-GPU
  builds; lanes are the easy number, slots are the hard one.
- Used server/workstation CPUs (Threadripper Pro, EPYC) pulled from
  Dell/Lenovo/HPE carry AMD PSB vendor-lock and will not boot retail
  boards — buy "unlocked" only and confirm with the seller.
- RAM must match BOTH type and speed; a correct-type but slow kit (e.g.
  DDR4-2400 RDIMM on a DDR4-3200 platform) leaves ~25% bandwidth behind.
- Consumer AMD/NVIDIA GPUs cap at 4 simultaneous displays.

## References

- references/platform-and-parts-notes.md — Threadripper/AM4 platform matrix,
  vendor-lock detail, DDR4 EOL pricing, Optane-as-swap notes.
