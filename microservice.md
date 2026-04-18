
#  coupling 

## type of coupling from loose to tight

### Domain

domain coupling indicate one micro service needs to intact with another micro service. 

### pass through
3 microservices A, B, C. A calling B with parameter (p1, p2), B don't really need p2 but B needs pass p2 to C to fullfill request. which means A needs know downstream of B (C).
```mermaid
sequenceDiagram
	Alice->>+John: Hello Join, how are you

```

### common coupling
A and B use common set of data. which means both A and B have direct access to a set of data, usually database. 

### content coupling
content coupling is bad format of common coupling. which means the content shared is not shared by policy or security or history reason. more likely hard to decide which service should own the data.

## split monolith to microservice
### facts
* extract application code easier than extract database. so if impossible to extract the application code. then it's almost impossible extract database.
	* **data first** if extract database first and it's possible. then extract db is possible.
	* **code first** even start code first, have a plan to extract db before extract code.
* can't rely on database for data integrity and transaction.

### patterns to decompose monolith
* parallel run. this is the shadow practical I do in fb
* feature toggle. kill switch. [statsig](https://www.statsig.com/)  [lunchdarkly](https://launchdarkly.com/)


## Error handling
### type of erros
* crash failure. server crash. jvm error...
* omission failure. no response at all.
* timing fail. time out or too late
* response fail. get response indicate fail
* arbitrary fail. Byzantine failure.

# communication between microservice
consideration of choose the mommunication.
* context operation. cloud, personal cloud. teams*
* needs in terms of reliable communication.
* acceptable lateycy.
* volume of communication. size of payload. number of calls...
## synchronous (blocking) 
rest over http
rpc

* problem. more deeper the call stacks, more microservice onvolved. slower performance and resource utilize*
## asynchronous 

queue based brokers
topic based brokers
common data. database of filesystem