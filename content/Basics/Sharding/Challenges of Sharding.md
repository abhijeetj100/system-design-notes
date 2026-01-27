---
title: Challenges of Sharding
draft: true
tags:
  - example-tag
---
1. Hot Spots
	- ![[sharding-challenges-hot-spots.png]]
	- Few shard could get high traffic.
	- Solutions:
		- **Compound Shard Key**: instead of user-id, you add an additional "suffix" or a piece of data before hashing.
			- Eg: hash(userId) + createdAt, so this would further distribute messi's posts among different shards and not just one
		- **Dedicated shard**:
			- A dedicated celebrity shard -> This could be a special hardware, maybe one with bigger and better resources, and whenever a hot shard is identified or a userId with high traffic -> we use directiry based sharding, update the lookup table saying if you're a celebrity, alot the Shard 4(celebrity shard) otherwise follow the hash-based sharding. with consistent sharding
			- ![[sharding-hot-spots-solution.png]]
2. Cross-shard operations
3. Maintaining Consistency