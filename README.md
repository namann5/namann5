# Naman Singh

**Full-stack developer · B.Tech CSE, GLA University · Class of 2028**

I like systems that don’t fail quietly. I build APIs with Node.js, Express, and MongoDB, and I’m often most interested in what happens at the boundaries: when a packet changes workers, a database goes away, or the same request arrives twice.

[Enter Namancraft](https://namann5.github.io/namancraft/) · [LinkedIn](https://www.linkedin.com/in/naman-singh-dev/) · [Email](mailto:naman.2002.as@gmail.com) · [Outlook](mailto:naman.singh05@outlook.com)

## The Handoff Atlas

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/handoff-atlas-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/handoff-atlas-light.svg">
  <img src="./assets/handoff-atlas-light.svg" width="100%" alt="A route through four experiments: replay a packet, return a scan, settle a duplicate request once, and step through a voxel portal.">
</picture>

### 01 / Replay · [Packet Analyzer](https://github.com/namann5/Packet_analyzer)

**Does adding workers change which packets pass?** I built a multithreaded C++ packet analyzer. For one 77,000-record capture, 50 replays across five worker counts produced the same decision digest. That’s evidence for repeatability on that fixture, not a production-readiness claim. [Replay evidence](https://github.com/namann5/Packet_analyzer/blob/main/RELEASE_GATE_MATRIX.md) · [13-job PR run](https://github.com/namann5/Packet_analyzer/actions/runs/50255349521)

### 02 / Return · [DeepScan](https://github.com/namann5/Ai_deepfake)

**Should an unavailable history store stop a scan?** On our synthetic-media detection project, I worked on the Express API and tests. I separated returning image and video scan results from saving them: if MongoDB is disconnected, the API still returns the result without a history entry. [My change](https://github.com/namann5/Ai_deepfake/commit/4c64ce3ab0e7a2517695a23b46b033cc13127eab)

### 03 / Settle · [UPI Mesh Demo](https://github.com/namann5/UpiWithoutInternet)

**What if several devices deliver the same request?** I explored delayed delivery with a simulated payment ledger. Multiple simulated devices can forward one request, but the demo records only one settlement. It uses neither real funds nor a real UPI connection.

### 04 / Enter · [Namancraft](https://namann5.github.io/namancraft/)

**What if a portfolio were somewhere you could walk?** In my Minecraft-inspired browser world, four portals lead to projects, achievements, info, and socials. The destination preloads during the portal transition, and the voxel mesher leaves out faces you can’t see. [World registry](https://github.com/namann5/namancraft/blob/main/src/world/craft/dimensions/worlds.js) · [Mesher](https://github.com/namann5/namancraft/blob/main/src/world/craft/dimensions/voxelMesh.js)

## Work reviewed by maintainers

**GirlScript Summer of Code 2026 · Top 50 Winner**

- [MergeShip #887](https://github.com/Coder-s-OG-s/MergeShip/pull/887): A weekly usage chart always showed zero. I changed it to read the same events and use the same UTC week boundaries as the summary cards.
- [UltimateHealth #2405](https://github.com/SB2318/UltimateHealth/pull/2405): A malformed history entry could crash the screen every time it opened. I repaired the history on read and added regression tests.

Both changes were merged. [Browse my merged pull requests](https://github.com/search?q=author%3Anamann5+is%3Apr+is%3Amerged&type=pullrequests)

## Practice bench

I use Java for [algorithm practice](https://github.com/namann5/LeetCode), from [breadth-first search](https://github.com/namann5/LeetCode/tree/main/0127-word-ladder) to [shortest paths](https://github.com/namann5/LeetCode/tree/main/0743-network-delay-time) and [dynamic programming](https://github.com/namann5/LeetCode/tree/main/0322-coin-change).

Open to **remote backend and full-stack internships** and **paid freelance work**.
