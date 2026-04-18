**migrate eligibility out of phoenix(ror)**

# projects or impact

## on-call (people, tech, ownership)
#### description
Before joining the company, Wellframe does not have an official on-call person. However, they do intend to have one because it is important to have someone available to answer questions and provide context when company knowledge is interrupted. I have established the following guidelines:
- **On-call responsibilities:** On-call individuals are responsible for coordinating issues, not attempting to resolve them directly. They should identify the appropriate owner and ensure that the progress of the issue is synchronized with the SEC. Additionally, they are responsible for managing the post-analyst.
- **On-call** personnel should ensure that they include significant timestamps of events and update those timestamps in the ticket comment area. 
- **Runbook creation:** A comprehensive runbook will be developed to outline the steps involved in resolving issues.
- **Trigger and rule of exception refinement:** The triggers and rules of exception will be meticulously refined to ensure their effectiveness and minimize unnecessary interventions.

#### challenges
-- No on-call culture, the on-call person is treated like a trash can, and everyone just dumps every bug report on them.
- Terrible log system, because the company uses microservices, a request can cross multiple services. The only way to link those logs together is by timestamp and then eyeballing to see if the logs from different services are related.
- Lack of documentation. A lot of developers leave the company after they cash out their stock. 
#### solution
- Schedule meetings with engineers, their managers, the product manager, and customer service representatives. Additionally, establish training agreements that outline the responsibilities of on-call personnel. While it is important to address incidental events, the focus should be on identifying the appropriate individual to handle incidents, taking note of incident history, and coordinating the progress of incident resolution.
- Define the runbook format and ensure that on-call personnel follow up on the creation of runbooks. The runbooks should adhere to the established format. Therefore, it is the on-call's responsibility to coordinate the individual responsible for fixing the issue, creating an incident report, and writing a runbook. The format may include new Datadog alerts and specific locations to determine the cause of the incident.
- Propose a new log solution that will be implemented across all services. 

##  copilot (ownership)
### description
As an early adopter of GitHub Copilot, I commenced experimenting with it at the end of 2022. However, when I joined the company, Wellframe prohibited the use of Copilot. I promptly raised this issue with my manager. In early 2023, my manager informed me that HealthEdge had planned to allow programmers to use Copilot. Furthermore, if I was willing to volunteer as an ambassador for Copilot, I would be considered.
### Challenge
- Despite being a senior engineer, the level of interest in the copilot was somewhat surprising.

### Solution
- Capture video demonstrations to illustrate how the copilot can be utilized to resolve tasks, ensuring that the senior engineer is most comfortable with the process.
- Compose unit tests and generate test data.
- Document the class and methods.
- Read code written in a language unfamiliar to the senior engineer.
- Host a meeting to allow developers to ask questions and gather insights into their intended use cases. One developer inquired about the possibility of code review.

## eligibility (tech, microservice)

##  Rls

#### description

Row-level security (RLS) is a requirement that has been pending implementation for an extended period. It is a regulatory requirement for patient privacy under the Health Insurance Portability and Accountability Act (HIPAA). For instance, care managers are only permitted to access the data of patients assigned to them. Wellframe has not been adopted for data isolation across all services due to resource constraints and other reasons that I am not privy to. A comprehensive library for RLS has been developed but has yet to be fully implemented into the services. It is anticipated that all Java applications will adopt this library and apply the necessary database constraints on tables to ensure data isolation.

#### challenge
- Every microservice developed without RLS in mind.
- The existing library is problematic, with multiple transaction managers, no developer adoption tools, no REST interceptor, no GRPC interceptor, and no Kafka publish, subscriber, and stream interceptors. 
- I need to migrate on the fly, but I cannot apply migration to all services simultaneously. Adding RLS to one service should not disrupt other services.

#### actions
- Accept the fact and make assumptions that the services are not designed and implemented with RLS in mind.
- Target a minimum code change in the services.
- Set up a rollout plan before making changes to the existing RLS Java library. This is important because the rollout plan will restrict the options we have in reimplementing the library. (The rollout plan is not my ideal, but at least guarantees the worst-case scenario. No data solution will be applied, but none of the existing behaviors will be affected. (Fall back to a single data source, the data source used before migration.))
- Simplify the RLS library design. Because the existing library requires significant changes in unit testing, which is a bad smell. After my simple changes, the following will be implemented:
    - Remove the primary bean.
    - Provide a few pre-set combinations that allow the service to choose.
    - Allow the service to create its own Spring Boot bean combinations if none of the combinations provided by the library are suitable.
- Add RLS metadata table creation and triggers to the library to reduce adoption efforts and unify the implementation.
- Add all API interceptors, both client and server sides. Including HTTP REST, GRPC, Kafka streams, and Pub/Sub.


## consolide the log cross team.

#### description

This issue is directly related to the challenges I encountered during my on-call week. As a new user of WellFrame, I am still unfamiliar with the intricate relationships between different services. A care manager report that a patient was unable to be invited, despite the system indicating that the patient was legitimate. (Incidentally, the eligibility code was in an incorrect format.) I spent an entire day investigating the reason for this error. While this practice is beneficial for learning about the company's business operations, it is detrimental to my on-call responsibilities, as the response time is significantly delayed. 

#### challenge
- Patient involvement in multiple microservices presents a challenge in identifying the root cause of the issue.
- Compliance with PHI regulations necessitates approval from a higher-ranking authority or the customer directly for database access requests.
- The absence of a unified tracking identifier across services necessitates reading the code of each service to determine the parameters it passes to the next service. This information can then be used to query the log of the next service and continue the process.
- Log formats vary, with some exception messages being split into multiple entries in the log. This is particularly problematic due to the use of Kubernetes, which can cause these entries to mix with other pods.

#### solutions
- Conduct research to identify an outbound solution. (Yes, OpenTelemetry and Spring do have Google Cloud Log Extension.)
- Write the code and deploy it to my personal development environments: integration gateway, Gambit, and Eligibility.
- During the ARB process, present the company-level design proposal that demonstrates how tracking IDs can assist developers in tracking the entire lifecycle of a request and minimizing access database requirements. Additionally, showcase the minimal impact of changes, such as log configuration files, dependency changes, and potential conflicts in certain services.
- Obtain support from both developers and managers after the ARB process.


## Eligibility

#### description
The eligibility service is a microservice that determines whether a patient is eligible to use the WellFrame mobile or web application. The application provides services such as searching for specialists, answering insurance-related questions, providing health suggestions, and reminding patients of import checklists for example if they forget do yearly check.

#### challenge
1. The business logic has already been implemented, and the product side still possesses the necessary knowledge. Therefore, it is necessary to read the code and verify whether it functions as intended.
2. The legacy code was written in Ruby on Rails. One of the objectives of the eligibility criteria is to move this portion of the code out of Ruby to the Eligibility service. However, the ORM does not match.
3. Migration planning is required to determine the appropriate time to disable the legacy service. Additionally, it is necessary to establish a measurement of migration success and implement a rollback plan.
4. the code in ruby keep changing so the logic in eligibility might out of sync before migration done.
5. Multiple protocols are in use:
    - OpenAPI
    - File-based
    - Kafka endpoints
6. Obstacles from the partner side include:
    - Authentication issues
    - Partner API capacity. A 2000/minute call limit may overwhelm their API.l
7. cornor case like multiple coverage. ruby using databaase view for business logic and I want to move those logic to code.

#### action take

If wide-scope regression is not feasible, consider implementing real-time code or database changes instead of resorting to rollbacks.

##### Challenge 5
- Proposal: Create a mock-service from our partner company, as they are our sister company. This will allow me to confirm all security and protocol settings. However, this proposal was rejected by our sister company because they refused to allow me to work in their code base. Therefore, I have created a mock-service internally.
- Prioritize patients from the given customer base based on their last eligibility status and any recent activities.

#### challenge 1 and 3
- Collect all existing Confluence pages and compare them with the codebase. Remove any outdated or inaccurate documents.
- Remove dead code. Several customers have canceled their contracts with Wellframe, but their import procedure remains in the codebase and is periodically updated as needed due to changes in the import procedure.
- Create a facade or API gateway in front of Phoenix. Initially, the proxy will forward all requests to Phoenix, but it will become critical in the future.
1. Shadow call: Clone incoming requests and forward a copy to an eligibility service I created. Compare the matrix returned from Phoenix with the result returned from the eligibility service. Then disregard the result from the eligibility service. I also create a python script to compare data between 
3. Dynamic route request to the eligibility service: Once confident in the result of the shadow service, modify the configuration in the integration service to route all requests from customers to the eligibility service.
4. This design is not entirely accurate. I intended to use a service dynamic change configuration, but it is a paid service, so it was denied by ARB. We are currently using CI/CD variables, which are not flexible and do not provide history tracking.
5. There is no need to shorten the database migration time because during the migration, API calls may occur twice. I can share the results or cache the results, but I have decided against doing so because it would increase complexity. Until a customer complains about the API calls, I will remove them. However, I have created a cache to reduce the number of API calls.

##### challenge 4
I have developed a Python script that regularly compares data between Phoenix and eligibility for customers who are shadowing. this actually happen capture not code change but manually update in database in phoenix.

#### challenge 7
This is a challenging situation because it is an on-one case and may not be captured by shadowing. When the patient has multiple coverage, the outcome is unpredictable. Therefore, I have decided to make a trade-off by using the same database view to avoid additional costs. However, I will add a technical debit ticket.


- call diagram. if A call B, then B call A back, then return A, cycle call. which means a service I A should split out C first which break cycle call
- in ruby code, is a direct call to a ruby class, kind of like a domain class get eligibility, no change it to a interface (@todo how do this in ruby 2) that verify what API we want to expose. the parameter provided by http headers. the query parameter, body... 
- a ci/cd environment that dynamic forward request to existing code or new micro service.
- shadow traffic, create python code compare the data between existing db and new micro service db.
- 1. create a new service called api-gateway. this the gateway for all future entry points of external api

- 1 dev-ops team setup proxy the make eligibility related request from load balance -> phoenix INTO load balanece -> api-gateway -> phoenix. at this stage, api-gateway do nothing but forward request to phoenix and forward response back to caller.
- @todo 

  

# what can do

## schema migration

- create view to mapping existing ORM classes.
- create shim layer between repo <-> database. or re-write repo as shim layer

# Data Synchronization

  

# Splitting the Database First, or the Code?

I usually Split Database and Code Together, database might do visual split instead of phycial split. the schema is about ownership.
