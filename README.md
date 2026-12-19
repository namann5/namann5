# Naman Singh

**Backend-leaning full-stack developer · Node.js and AI tooling · B.Tech CSE, GLA University ’28**

I like systems that don’t fail quietly. What happens when the database goes offline, when the worker count changes, or when someone steps into a world that hasn’t loaded yet?

[Outlook](mailto:naman.singh05@outlook.com) · [Gmail](mailto:naman.2002.as@gmail.com) · [LinkedIn](https://www.linkedin.com/in/naman-singh-dev/)  
Open to remote software engineering internships and paid freelance work.

## The Handoff Atlas

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/handoff-atlas-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/handoff-atlas-light.svg">
  <img src="./assets/handoff-atlas-light.svg" width="100%" alt="A route through four experiments: replay a packet, return a scan, settle a duplicate request once, and step through a voxel portal.">
</picture>

### Replay / [Packet Analyzer](https://github.com/namann5/Packet_analyzer)

I built a multithreaded C++ packet inspection engine. To check whether scheduling changed decisions, I replayed one 77,000-record capture 50 times across five worker counts. The decision digest stayed the same on that fixture. [Release evidence](https://github.com/namann5/Packet_analyzer/blob/main/RELEASE_GATE_MATRIX.md)

### Return / [DeepScan](https://github.com/namann5/Ai_deepfake)

Our team built a tool that flags potentially synthetic images and video. I contributed to the Express API and tests. I changed the scan endpoints so that when MongoDB is disconnected, callers still get results without a history entry. [My change](https://github.com/namann5/Ai_deepfake/commit/4c64ce3ab0e7a2517695a23b46b033cc13127eab)

### Settle / [UPI Mesh Demo](https://github.com/namann5/UpiWithoutInternet)

I used a simulated ledger to explore duplicate delivery: multiple simulated devices can relay one request, but the ledger records one settlement. No real funds or payment network.

### Enter / [Namancraft](https://namann5.github.io/namancraft/)

I made my portfolio a walkable voxel world. Portals preload their destinations during the transition, and the mesher skips hidden faces. [Explore the code](https://github.com/namann5/namancraft)

## Work reviewed by maintainers

**GirlScript Summer of Code 2026 · Top 50 Winner**

- [MergeShip #887](https://github.com/Coder-s-OG-s/MergeShip/pull/887): Fixed an always-zero usage chart by using the real events and matching the summary’s UTC week boundaries.
- [UltimateHealth #2405](https://github.com/SB2318/UltimateHealth/pull/2405): Fixed a reading-history crash by repairing invalid entries on read and adding regression tests.

I use Java for [data structures and algorithms practice](https://github.com/namann5/LeetCode).
