# key concept

## Broker
## producer

## consumer

## topic

topic is a logic concept, producer send event to topic, consumer subscribe event from topic, the topic is the  catalog of events.  
## partition

A topic will has one or multiple partitions. an event will not duplicate between partitions of the (same) topic. Kafka only guarantee the order of event in same partition. the order of events of same topic is NOT guaranteed. 
#### partition replica

a partition could have multiple replica. The events are identical between partition replica. keep in at any given time. only lead replica receive event and sent event to consumer. follower replica only do the backup.

The follower replica's data might behind the lead, it's configurable how much delay is acceptable. the will affect write performance, for example. 0 torrence, 3 replicas, then broker will wait all 3 replica confirmed receive the event before ack producer event received. 
- producer **acks** property determine how many ack received by lead from replica is good enough to send ack to producer

- OSR replica. out of sync replica. (replica far away from leader in data sync)
- ISR In sync replica. replica data is close or identical with leader.

#### HW (high water)
#### LEO (log end offset)
The events between HW and LEO are invisible for consumer. only event BEFORE HW are readable.

# producer
### producer interceptor
- don't change key, partition, topic in interceptor. 
- interceptor onAcknowledgement() will be executed before result future.onXXX() method. And this will executed in producer's IO thread. make logic simple and try not access other IO like database.
- 2 threads running in producer
	- main thread. interceptor, ser/deser -> record-accumulator 
	- sender thread. record-accumulator -> create request -> network client -> inflightRequests. The sender also send special inflightRequest that request metadata of topic such as active nodes. number of partitions


# Consumer

- it's OK consumer subscribe to multiple topic.
- consumer could use regular expression specific the topics to subscribe. if new topic added after consumer subscribe with regular expression. consumer will receive event from new topic without restart/resubscribe.
- consumer support pull operation only. no push supported. 
- the consumer will not consume event by order of partition. example. if consumer get allocated partition A and B, and receive collection of messages from both A and B in single pull. it will not process A first then B.
- new consumer group join the topic, by default it start from last event unless set differently. If a consumer group having reach topic topic for 7 days(default, could be set), the consumer group will be treat as a new consumer group which means colnsumer_offets will be reset.
### Consumer group
A consumer will always belongs to a consumer group. even the group might has only one consumer. It's **important** topic and consumer group is 1:1 relationship. which means the event of a topic sent to consumer group once.

Inside consumer group, the partition and consumer is 1:1 relationship. event from same partition will always route to same consumer.

consumer group is logic concept, at the time consumer register itself to broker, it needs give the name of the consumer group belongs to. **group.id** of properties config

# offset
In a partition event offset is unique. Actually there are 2 offset concepts. 
- consumer offset. this is the offset of a consumer group at. say if consumer group already read to offset x, then the offset of consumer group is x+1, consumer offset are stored in topic internal storage. consumer using commit method to submit this offset
- event offset. the unique offset of event in partition. 

## commit offset
by default offset commit automatically. By default, consumer calculate max offset each partition every 5 seconds and commit the offset at the poll method.

we can manually commit, either sync or async.

## rebalance
- during re-balance, consumer group is not usable.
- re-balance will case partition lost the status of consumer temperately because transfer ownership.
- ConsumerRebalanceListener, we can register listener at the time call .subscribe(, listener);
	- onPartitionsRevoked(...) will be called before rebalance and after consumer stop polling events.
	- onPartitionsAssigned()... will be called after rebalance and before consumer top polling events.
- 
