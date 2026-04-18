# features

- linking the personal account to mint(auth, oauth, raml…)
- show history of my spending activity
- alert base one my preference?(base on my exp with chase.com)
- monthly summary or last 30 days summary?(no necessary be stream)

non functional requirement

- availability
- consistency? maybe not? it’s a snopshot anyway

buy out

horizontal scale. because there are no relationship between users.

  

## components:

- data collector, the collecor, collect do 2 things. receive transaction information from bank, and publish the transaction to topic, this is scalable by adding new collector. partition by user id so a user will only be assign to one collector. and
    - rest api
    - webhook
    - topic?
    - pull
    - file
- grant access to bank..
    - oauth2
    - raml
- first kafka queue. which collector push raw data into, use id could be used for select kafka partition.
    - topic per org (because serialize and deserialize might be different)
    - stateless. those are independent event. those event are fact that has nothing to do with whatever state it has in mint
- flink stream handler. have db, has cache.
    - map message to activity. transfer money, receive payment….