# Naman Singh

**Full-stack developer focused on Node.js APIs · B.Tech CSE, GLA University · 2028**

I like systems that don’t fail quietly. If a database goes offline, does the scan still come back? If I replay the same capture with more workers, do the same packets get through? Those are the questions I build around.

**Open to remote backend and full-stack internships and paid freelance work.**  
[Email · Outlook](mailto:naman.singh05@outlook.com) · [Gmail](mailto:naman.2002.as@gmail.com) · [LinkedIn](https://www.linkedin.com/in/naman-singh-dev/) · [Play Namancraft](https://namann5.github.io/namancraft/)

**What I’d show in an interview:** [My Express fallback when MongoDB goes offline](https://github.com/namann5/Ai_deepfake/commit/4c64ce3ab0e7a2517695a23b46b033cc13127eab) · [50 packet replays, one decision digest](https://github.com/namann5/Packet_analyzer/blob/main/RELEASE_GATE_MATRIX.md) · [GSSoC ’26 Top 50 · merged work](#work-reviewed-by-maintainers)

## The Handoff Atlas

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/handoff-atlas-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/handoff-atlas-light.svg">
  <img src="./assets/handoff-atlas-light.svg" width="100%" alt="A route through four experiments: replay a packet, return a scan, settle a duplicate request once, and step through a voxel portal.">
</picture>

Four projects, four moments when something changes hands: a packet, a scan result, a payment message, and finally the person reading this.

### 01 / Replay · [Packet Analyzer](https://github.com/namann5/Packet_analyzer)

**More workers → same packet decisions.** I built a multithreaded C++ analyzer and replayed one 77,000-record capture across five worker counts. All 50 runs produced the same decision digest on that fixture. [Replay evidence](https://github.com/namann5/Packet_analyzer/blob/main/RELEASE_GATE_MATRIX.md) · [13-job CI run](https://github.com/namann5/Packet_analyzer/actions/runs/50255349521)

### 02 / Return · [DeepScan](https://github.com/namann5/Ai_deepfake)

**MongoDB disconnects → the scan still comes back.** I worked on the Express API and tests for our deepfake detection project. I changed the image and video endpoints so results still reach the caller when MongoDB is disconnected, without writing a history entry. [My commit](https://github.com/namann5/Ai_deepfake/commit/4c64ce3ab0e7a2517695a23b46b033cc13127eab)

### 03 / Settle · [UPI Mesh Demo](https://github.com/namann5/UpiWithoutInternet)

**Duplicate deliveries → one settlement.** In this payment simulation, multiple devices can forward the same request, but the ledger records it once. No real funds or UPI connection.

### 04 / Enter · [Namancraft](https://namann5.github.io/namancraft/)

**Step into a portal → the next world loads during the transition.** I turned my portfolio into a walkable Minecraft-inspired world. Four portals lead to projects, achievements, info, and socials. The voxel mesher skips hidden faces instead of drawing geometry you’ll never see. [World registry](https://github.com/namann5/namancraft/blob/main/src/world/craft/dimensions/worlds.js) · [Voxel mesher](https://github.com/namann5/namancraft/blob/main/src/world/craft/dimensions/voxelMesh.js)

## Work reviewed by maintainers

**GirlScript Summer of Code 2026 · Top 50 Winner**

- [MergeShip #887](https://github.com/Coder-s-OG-s/MergeShip/pull/887): Fixed a weekly usage chart that always read zero by using the same source events and UTC week boundaries as the summary cards.
- [UltimateHealth #2405](https://github.com/SB2318/UltimateHealth/pull/2405): Repaired malformed history entries on read so the screen could open again, with regression tests for the failure.

Both changes were merged. [Browse my merged pull requests](https://github.com/search?q=author%3Anamann5+is%3Apr+is%3Amerged&type=pullrequests)

## Practice bench

I practice DSA in Java. Three entries from my notebook: [Word Ladder · BFS](https://github.com/namann5/LeetCode/tree/main/0127-word-ladder), [Network Delay Time · shortest paths](https://github.com/namann5/LeetCode/tree/main/0743-network-delay-time), and [Coin Change · dynamic programming](https://github.com/namann5/LeetCode/tree/main/0322-coin-change).
