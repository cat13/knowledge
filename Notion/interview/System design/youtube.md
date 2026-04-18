# function requirement.

## upload

### diagram

user → lb → app server → db (meta data, title, description. tags, resolutions, url to original video, user id), metadata could be nosql and using an id to get the metadata. so a regular db user id → metadata_id

user → save original video to s3 → queue → encoding and divide video into small segments→ gcp cloud storage (encoded) or cdn

upload video → split chunk → push chunk to rabbitmq(order doesn’t matter because we have chunk id) → database and s3 cheaper

  

point calculate how many encoding servier say 10m upload a day and 5 mins to encode a video and 1 vidoe has 5 resolution.

## watch

table: subscribe table [user_id, author_id]

table: deny_table [user_id, author_id]

comment table [videoid, timestamp, user_id, content]

video chunk table [video id, chunk order, encoding, url…]

db choice, regular sql db should be fine which upoort btree.

or using Cassandra's design uses primary keys to prioritize efficient write operations and fast retrieval of data. **It**  
**is usually not suitable for applications that rely heavily on complex**  
**querying, ad-hoc queries, or joins, because these operations can be less**  
**performant in Cassandra**  
.

  

- list of videos at the time I’m open youbute.{suggestion and blocked per my setting}
- watching description
- watching comment
- comment
- search video
- change quality of video
- got notified if sub updated
- refresh watching list regularly
- speed per device network condition
- multiple devices platform

# non functional requirement

## reliability

support high scale level billion user view 5 video per day and 1/100 of user upload view per day

## availability

## maybe low consistency?

for example , when I fresh and don’t see the latest upload video, say (5)? mins delay