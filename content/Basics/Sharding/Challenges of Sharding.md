---
title: Challenges of Sharding
draft: false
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
	- ![[sharding-challenges-cross-shard-operations.png]]
	- this gets expensive since we need to wait and fetch data from multiple shards.
	- This happens when your shard key doesn't align well with the queries.
	- "Can't be completely removed"
	- BUT
	- Choose a good shard key
	- **Cache** the result of some **expensive** **queries** (with TTL)
		- ![[cache-expensive-queries.png]]
	- or, **denormalize** the data -> related info lives together -> process of repeating data for making queries faster at expensive of multiple writes
		- if querying shard 1 and shard 2 data, we could put along the data from shard 2 along with shard 1, now we only need to hit shard 1, and get the data.
		- But now since that data lives in both the shard 1 and 2, on updates, you need to update them at both the places(multiple writes)
		- Reads - simple, but writes - complex
		- 
3. Maintaining Consistency
	- ![[maintaining-consistency-shard-challenges.png]]
	- Since these are now on different shards, these transactions wouldn't be ATOMIC with respect to each other, like they were in a single DB.
	- **Solution**:
	- **Two Phased Commit (2PC)**
		- Central coordinator
		- asks everyone are you ready?
		- when yes, then it commits
		- in practice -> its very slow and fragile.
		- if the coordinator/shard fails, it can get stuck(very hard lock)
		- so always try to avoid 2PC
	- **Try to avoid *cross shard transactions***: try to keep them on a single db/shard (but not always achievable)
	- **Saga Pattern** (dive a bit deeper)
		- uses a sequence of smaller operations
		- each action has a **compensating action**, which runs if anything fails.
			- Step 1, deduct amount from Bob
			- Step 2, add amount to Alice. But if it fails:
				- It runs the compensating action for step 2
					- refund bob $5
	- 