# select data storage 
## document db. mango
- tree of ONE to many relationships. typically load **entire** tree at once.
- NOT document many - many relationship present
## Column-Oriented Storage
- a lot of columns 100+
- lot of rows trillions of rows. petabytes of data, 
- usually only query few 3-5 columns a time is enough to fit requirement .
## eventually consistent system
- Out of order reader because the read might not read from same duplicate. and Replication lag existing
##  concurrent operation
- as long as operation A and B don't know each other, they could conside concurrent operation because no order gurentee 
- good example. me and my wife both adding item to amazon shopping cart and because we are in fight so not speak each other.but we both agree don't do check out until reach 35$ free shipping. 
## global partition index
- create index globally conver all partitions. so search by index first(query) to set of keys, using key to get partitions and accumulate results together.
- so frequent used search term could be used to create a index. ** update remove index **

## Monotonic Versus Time-of-Day Clocks
- monotonic t ime never reset back but time of day clock will do.
- time of day clock might reset to sync with NTP
- monotonic clock is for duration. how much time past, check absolute time of monotonic time is pointless. no such thing monday or Jan 1st

## linearizable

- In a linearizable system, as soon as one client successfully completes a write, all cli‐ents reading from the database must be able to see the value just written. Maintaining the illusion of a single copy of the data means guaranteeing that the value read is the most recent, up-to-date value, and doesn’t come from a stale cache or replica. In other words, linearizability is a recency guarantee.

# order

## Ordering and Causality
- system obeys the ordering imposed by causality, we say that it is causally consistent.
- In many cases, systems that appear to require linearizability in fact only really require causal consistency, which can be implemented more efficiently.
- In order to determine causal dependencies, we need some way of describing the “knowledge” of a node in the system, in other word, the action node take is base on certain knowledge. how to describe the "certain knowledge", sequence number is good candidate.
- Only master/leader node allow increase sequence number 
- No leader db., [node, sequence] (1, 1), (2,1)
	- if node is identical bigger sequence number is later in order
	- if sequence identical, bigger node number the later in order
	- how to prevent (1,2), (2,1)? every request, always using latest squeence no matter what current sequence value of node has.