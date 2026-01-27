---
title: Intro to Sharding
draft: false
tags:
  - basics
  - sharding
---
URL: https://www.youtube.com/watch?v=L521gizea4s&list=PL5q3E8eRUieVFeK1oLahJ8KONkAxDpqk2&index=2
- When:
	- Vertical scaling, increase DB size.
		- ![[Sharding Vertical Scaling.png]]
		- expensive
		- not scalable
	- Sharding (horizontal scaling)
		- ![[Sharding intro.png]]
		- split data into different db (shards)
			- their own CPY,, memory, stc...
- How to Share (split) your data?
	- What to shared by (*shard key*)
		- field
		- column key
	- How to distribute data?
		- strategy
			- eg: split data using id into ranges
- **Choosing a shard key:**
	- ![[Choosing a shard key.png]]
	- high cardinality -> field with high number of unique values, so that easy to distribute among shards.
	- even distribution -> should naturally spread out
	- aligns with queries -> should match with how we query our data
		- eg, get all posts by a user, shard key could be "user_id"
- Examples for Good/Bad shard leys:
	- ![[good bad shard key examples.png]]
	- "**isPremium**": only get 2 groups at max (low cardinaality)
	- **createdAt**: eg, fetching most recent posts will make the latest year (eg. 2025) a **hot shard**, most traffic would go to shared 2025
- **How to distribute data (strategy):** **best when in interviews***
	1.  Ranged Based: (not mostly used in production)
		- user_id -> split it into simple ranges. Eg: 0-10M, 10-20M, 60-40M
		- This can lead to uneven distribution
		- New users could be more active, so traffic mmight make the high ranged shard a hot shard.
	2. Hash Based: (used often in production)
		- ![[Hash Based Sharding.png]]
		- It has a Hash Function that is used to generate a key value for the shard key.
		- Even distribution.
		- **Problems**
			- Wen we add/remove a shared, rebalancing occurs, we would have to rebalance every shared as the hash function most probably changed. ( huge reshuffling )
			- so we use "Consistent Hashing": [Video](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa29qeHZIdWFBZTZNbU5XS0NuNkRZb1JIZldkZ3xBQ3Jtc0tsa2J4d1o4bkZYak96QWNXSEZvUm5WR0czQV9DdEE4R3ZKbzZ4Z1pqbkRfYXdZOTBwM0Vsd1RtMEYxY2l3M2RiUERBaEplSlNJel9CWEhXakNNWkk4NUhFRXhhb1hPaEVCbXdlRi1pclNCYTktLUlxbw&q=https%3A%2F%2Fwww.hellointerview.com%2Flearn%2Fsystem-design%2Fdeep-dives%2Fconsistent-hashing&v=L521gizea4s) (eliminates the giant reschuffling problem)
			- Hash Based sharding with consistent hasing
	3. Directory-Based Sharding
		- ![[Directory Based Sharding.png]]
		- Instead of a hash function, this uses a **lookup table**
		- for each user, you save which shard they belong to.
		- **Advantages**:
			- Flexibility, if suddenly a user becomes hot, we can update the lookup table to just move it to a new shard by updating the mapping
			- if shards get overloaded, we can redistribute with this map
		- **Disadvantages**:
			- Extra latency, always one call for lookup table then query the shard(s).
			- Single point of failure, if lookup)table fails, everything fails!!!
		- In interviews, it's "***almost never the right answer***".
		- 