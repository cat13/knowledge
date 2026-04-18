# Key Information

|   |   |
|---|---|
|**Objective**|_What is the goal of this document?_<br><br>_Who is the audience of this document?_<br><br>_Is it to document research for a spike or spec out dependencies for a feature?_<br><br>_Is it for something else?_|
|**Background**|_As Wellframe continues to expand it’s partnerships with customers, it can be expected that there will be some churn. As part of the offboarding plan, Wellframe needs to be able to scrub the data of a particular customer (hospital) to PHI and security-related info. Moreover the process needs to be completed in such a way that certain aspects of the data are preserved for usage by the Data Science Team. In conjunction with the DSA, the platform team came up with an approach to handle it._|
|**Jira Ticket(s)**|[![](https://wellframe.atlassian.net/rest/api/2/universal_avatar/view/type/issuetype/avatar/10300?size=medium)INIT-122](https://wellframe.atlassian.net/browse/INIT-122) - Deleting Customer Data From Each Service At Contract Termination Done specifically [![](https://wellframe.atlassian.net/images/icons/issuetypes/epic.svg)PLAT-884](https://wellframe.atlassian.net/browse/PLAT-884) - Delete Customer Data From Each Service (Orchestration approach) Done|
|**Terminology**|_Include any terminology or terms that need definition_|

#  Requirements

## Functional Requirements:

_Include user stories and functional requirements. This can be epic level user stories or individual detailed user stories_

##  Non Functional Requirements:

_Include non functional requirements_

### 1) Security:

_Does your design store or transmit sensitive information? Does the security department require adherence to specific standards? What security best practices are used?_

### 2) Privacy:

_Does your design advocate for data minimization and protection of member and staff PHI and PII data. If so how?_

### 3) Performance:

_How quickly does the system respond to users’ actions, or how long does a user wait for a specific operation to happen?_

### 4) Capacity:

_What are your system’s storage requirements, today and in the future? How will your system scale up for increasing volume demands?_

### 5) Reliability and Availability:

_What is the critical failure time under normal usage? Does a user need access to this all hours of every day?_

### 6) Scalability:

_What are the highest workloads under which the system will still perform as expected?_

### 7) Usability:

_How easy is it to use the product? What defines the experience of using the product?_

### 8) Logging:

_What are the logging considerations? What information will be logged?_

### 9) Alerting and Observability:

_Who will be alerted in case of errors, what are the different alerting scenarios? How will observability be configured and what are the different parameters?_

### 10) Accessibility:

_Explain any frontend accessibility design considerations_

### 11) Configurations:

_Explain app configurations example : App properties or yml , any DB connections etc._

## III) Assumptions:

_List any design assumptions you are making_

## IV) Test Strategy:

_Include a plan for how to test the requirements. How should an engineer verify the work?_

# C) System Architecture

_Include system architecture diagram and explanation_

# D) Detailed Design