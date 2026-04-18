- clarify question
    
    - share what you know about the system like ‘facebook message’… if not familiar with system, request interviewee fill in
        - list features you know
        - give quick work flow of the features
        - if it’s long list of features, check if it’s necessary constrain the features which is solable within an hour.
    - numbers
        - list of major players in the list of features. such as how many users we talking about, how many messages sent per day an user…
        - Understand the interactions between these players. Determine whether they can be isolated into small groups without affecting features, or if they will inevitably connect with each other in one way or another. List all possible interactions.
        - give assumptions in front if some estimations required. like 100 transactions could a db could handle. 500 requests a fastapi server could handle.
    - **asking is this make sense so far to collect feedback.**
    - Simple diagram is good enough to start with
        - 1 user
        - 1 load balancer
        - few api-gateway
        - one server per api-gateway
        - one db.
    - outline database design. focus on
        - storage choice, s3, postgres. cassandra. kafka. //todo understand major storage solutions in market what what they good for
        - schema design. no necessary have all details. the most important is the relationship between tables. so focus one pk, one to many or many to one. the columns could added later at design features.
        - explain why choice certain storage solution, explain why schema design the way it is.
    - **ramp up and out linke how it meets the requirements.**
    
      
    
      
    
    todo understand postgres replica.
    
    [[flight notification]]
    
    [[youtube]]
    
    [[mint.com]]