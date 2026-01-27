---
title: Sharding in System Design Interviews
draft: false
tags:
  - sharding
---
![[sharding-in-system-design-interviews.png]]
- A bigger single postgres instance would not maintainable and get expensive
- Same for write and read queries, can get slow for huge number of queries
- Distribute the load across the shards


#4 -> we are going to start with 10 shards, which gives us room for significant growth, but consistent hashing will make it easier for us to add shards later and re-shard the data if we need to and if we end up meeting capacity.