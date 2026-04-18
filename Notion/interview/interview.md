## company

Caresyntax java/typescript… aws and google cloud

  

# companies

[[interview/datadog|datadog]]

  

[[System design]]

  

## Questions

  

I proposed and implemented distributed tracking in Wellframe's microservices. Now, for the first time, developers can correlate requests across the core microservices. This feature enables developers to debug production issues using logs and tracing IDs, and to analyze performance issues with Google Cloud Trace. This method accelerates tracking and root cause analysis in a production environment by a factor of 10. Efforts to implement this in additional microservices are currently in progress.

  

## how to motivate other developer

1. given example, show instead of tell.
    1. doing personal poc in advance
    2. create basic examples
2. prioritize and categorize
    1. close working with stakeholder(usually product manager) to make sure we are all agree on the prioritize.
    2. categories tasks into effort from engineer point of view. I myself usually measure by the money cost, this including risk…
    3. focus on low cost high priority task first. find out potential blocker.
3. explain why and how. . The why refers to the reason or the rationale behind the problem, such as why it matters to the users, why it affects the business goals, or why it violates the usability principles or standards
4. involve and collaborate. encourage developer using their own product.

  

# deep dive project in vivihealth and wellframe

### Vivihealth

Vivi Health is a company that supports patients, clinics, and relatives of patients with addictions to drugs and alcohol. They provide clinics with reports on patient progress and send alerts if data analysts detect concerning trends. These signals could come from biological data, GPS tracking near locations like bars, or attendance records of group meetings.

//**problem resolve.**

I briefly consulted for Vivi Health. The lead engineers had quit due to a poor relationship with the CEO, just 2 or 3 weeks before I came onboard. These lead engineers had left behind scant documentation, so the remaining two backend engineers could barely provide the information I needed.

### challenge

1. No onboard document.
2. No ramp up guide from senior engineer.

Upon my onboarding, I was given several customer support tickets to tackle. These included issues like alerts not being sent out to clinics, or multiple meetings being scheduled simultaneously. I resolved these by familiarizing myself with the code and studying GCP and Kubernetes. After about two weeks, it became clear that Vivi's infrastructure had some issues. It was difficult to pinpoint exactly where to start fixing them. Moreover, I realized that if I continued to work on these endless customer support tasks, I wouldn't have time to address the root causes. Besides, these tasks were rather monotonous.

### how do I handle it

1. Troubleshooting customer support bugs offers a learning opportunity. It allows me to read code, understand how various services interact, comprehend the database schema, and familiarize myself with Google Cloud Platform (GCP).
2. Upon identifying patterns in customer support bugs, I began creating Python scripts to expedite investigations. This process solidified my understanding of the infrastructure, domain, and database schema and how to work with GCP and k8s
3. These scripts have freed me from repetitive troubleshooting. Now, I can delegate this task to other backend developers and concentrate on challenges that interest me.

//**setup direction.**

ViviHealth's infrastructure has several issues that make it difficult to identify bottlenecks or weak points. The service consists of seven microservices. Given the short-term nature of my contract and my discussion with the CTO, I don't have the time to fully understand the entire codebase and infrastructure.

### challenge

1. Dealing with numerous issues at once can make it challenging to decide where to start.
2. I had limited time, so I needed to move faster.
3. The problems identified by reading code may not necessarily be the most pressing issues.

I suggest using tools provided by Google Cloud Platform (GCP) to help identify bottlenecks and potential problems. GCP allows for alerts to be created from saved log queries. While not an optimal solution, it offers an immediate feature that alerts the backend developer when a key error occurs.

## how do I handle it

1. I believe that GCP provides the tools to address most pressing issues, so my role involves identifying these tools.
2. I use the GCP log explorer and metric monitor to identify the top errors, determine the most critical one, and prioritize fixing it.
3. I add a few log statements to the most important features provided by the business department. If a log statement is triggered, the log explorer generates an alert. This applies to BAC and failed scheduled jobs.

  

btw why vivi difficult, too many error log hard to locate really issue.

  

### Quick Problem Resolution Skills

Three weeks ago, ViviHealth contacted me due to some issues they were experiencing. Their backend engineer was out of ideas, so they asked if I could assist. I agreed to quickly review their situation and offer any guidance I could.

These were the issues:

1. Their application would randomly freeze due to database connection exhaustion.
2. Patients or care managers were reporting random loss of matrix data.
3. There was a significant increase in billing, about 5-6 times, starting from November 2023.

Here's how I resolved these issues:

1. I discovered that they had started a new service involving a contract with a company named TT to collect bio signals. They also signed new contracts with two more clinics. The contracted company began transmitting bio signals around November through TT.
2. I inspected the system log for any signals and found numerous daytime database connection timeouts, coinciding with TT sending many bio signals to ViviHealth.
3. I had a conversation with the CTO of ViviHealth to:
    1. Increase the cap on the number of database connections to mitigate availability issue first.
    2. Assess whether they really needed a bio-signal every 3 seconds. If not, I proposed data sampling to reduce costs. I then handed this over to ViviHealth's backend developer for long-term implementation.
    3. The existing workflow involved TT calling a webhook, which then processed the category and published data to different PubSub topics. A data algorithm subscribed to these topics, analyzed the signals, and converted them into statistical data like stress levels. The data algorithm then called a microservice RESTful API to save this data to the database. This REST call was heavy during the day and less so at night. Instead of using a RESTful API, I proposed using **PubSub**, which ViviHealth was already using to accept stress data. By pulling messages from the PubSub at a fixed rate, we could balance the database operations per second.
        1. I provided a quick solution.
        2. I avoided introducing new technology to ViviHealth as they already had a lot on their plate.
        3. I agreed with their proposal to partition the BigQuery table.

**Follow-up after a few weeks**

After implementing these actions, there was a slight reduction in costs, less data loss, and fewer database jams and exceptions. There were barely any lost data reports, but the overall cost was still high.

Upon checking the vital database, I found the sampling wasn't working as expected. I still saw records for each patient every 3-5 seconds. On checking the matrix of topics, I noticed an average of 1800s * 60s * 60m * 24 messages a day. This indicated that they should have about 6400 patients minimum, but they didn't. I suspected an input-side issue. I wrote a code that recorded the last timestamp of the input record and dropped all inputs if the new data was older than the last timestamp. I also added a distribution lock in Redis to prevent data from the same patient being sent to 2 nodes at the same time. This significantly reduced the number of messages in the topic.

  

  

  

### Wellframe

Wellframe is a company that assists care managers in monitoring and supporting patients. We serve hospitals and clinics. Our digital platform enables these institutions to effectively track patient status, encourage healthy lifestyles, and handle insurance-related tasks such as forms and claims.

I'm an application developer who participates in the development of three microservices: one for the core business, one for coordinating eligibility sync, and one that acts as an API Gateway with Spring boot, k8s, kaka and redis and sql database.

During a scrum meeting, a need for a dynamic secret solution to store partner secrets for API calls was brought up by a team member. I wasn't certain about the solution, but I was confident that GCP would offer one, as this isn't a unique need. Since my colleague was already busy, I took the initiative to find a solution. I came across GCP's secret manager and developed a proof-of-concept project for it.

Once we commence our on-call duties, I start to encounter real challenges.

## challenge

1. Poor on-call practice: The on-call personnel are expected to fix all issues, even those that are beyond the scope of all engineers, including those who have been with the company for many years.
2. Technical debt: The company suffered two major losses when it was acquired by HealthEdge, leading to many engineers cashing out and leaving the company.
3. Lack of a runbook and microservices makes it difficult to understand what's happening.

## how do I handle it

1. Question current practices and consider having an on-call hub to resolve issues instead of a single person.
2. Propose enhancing observability. While we have Datadog integration, it only provides trace and basic performance analysis, lacking log support.
3. Once the proposal is approved, assign the research task to myself, focusing on improving log quality. I aim to:
    1. Minimize engineering effort.
    2. Make a significant early-stage impact so the company invests more resources in this task.
4. I present a solution using structured logs. The trace ID in the log allows us to correlate logs across multiple microservices. I demonstrated this during a company-wide design meetup. The positive feedback make all teams agree
    
    1. Use the same log format across all microservices.
    
    and I propose the following:
    
    1. Propagate tracking to the Kafka message header.
    2. Enable log analysis, which is necessary for my next goal: using log analysis to proactively detect key failures like slow or failed invitations. This is challenging as it involves patient reaction, Kafka, and multiple services. It's difficult to add alerts or logs in a single service to reveal the issue.

## what I do in fb/akamai

### Infrastructure Team

At Facebook, I am part of the infrastructure team that utilizes GraphQL over RESTful APIs to facilitate data services access for Android, iOS, and React. This allows features like viewing online friends, joining waiting rooms, and seeing live comments on Facebook's homepage.

My responsibilities involve:

1. Developing and maintaining Android libraries for Facebook, Instagram, Oculus, and Portal. This includes creating new features using Java, Kotlin, C++, Rust, and JavaScript, server-side development, and health monitoring.
2. Assisting in product development by understanding client needs and recommending appropriate tools to fulfill their immediate and future requirements.
3. Identifying areas within our library that need improvement based on user and internal feedback, and exploring new technologies to enhance these areas for the upcoming half-year.
4. Creating a roadmap for my projects, dividing them into tasks, and mentoring junior developers.
5. Taking part in on-call duties one week per month, which involves monitoring library health, responding to alerts, and providing real-time support to production developers.

At Akamai, my role is more structured due to the company's waterfall approach. I collect requirements from the product manager, propose feedback or alternative solutions, approve the requirements, design and implement solutions, divide the project into tasks, and work with the team. The tech stack includes Java, Spring, Spring Boot, Hibernate, and a database.

At Placester, a startup, I design and develop the product based on the specifications given by the product manager. I use Scala, Kotlin, and Java, often with MySQL as the database.

At Isobar, my main focus is on design.

# question category

important skills

# Stress handling

The book discusses both short-term and long-term stress. Short-term stress is usually due to on-call responsibilities, while long-term stress typically arises from the pressure to deliver work on time.

Here are some general strategies to manage stress:

1. Identify the primary source of stress and address it. Having been in the industry for a while, one rule remains unchanged: the more domain knowledge I have, the less stress I experience.
2. Understand requirement of my position. If I always questioning whether I’m doing well, set up 1:1 meetings with my manager and peers. Get feedback to see if I’m on the right track.
3. Fit into the culture. Facebook is a post-centric company, and posting is a major communication method. Even though I personally don't enjoy this, it's not something I can change. So, it's important to adapt and make more posts about my progress and projects.
4. Recognize my needs and step back when necessary. After an exhausting year, I candidly informed my manager and peers that I wasn't aiming for high performance scores, but rather desired to slow down. They understood my perspective.
5. Manage multitasking. At Facebook, I sometimes found it challenging to handle multiple tasks simultaneously due to the need to support multiple developments at the same time in an unpredictable environment. I decided to use software, like Notion, to help me manage my time more efficiently by tracking all related tasks.
6. Avoid tasks my genuinely dislike. Communicate with your manager to ensure we're on the same page, and if expectations don't match, develop a plan together.

  

# Problem solving

  

  

### **What are the advantages of good teamwork?**

share knowledge. positive environment. a good teamwork that even something is no my project, I still feel success once it delivered, I might give advice or maybe I just give some feedback anyway.

### new team member

the first half 1:1 per week. continue if we working on same project, answer questions.

### **What do you enjoy about working in a team?**

I know I have backup. I know I have support out there that will to help at the time I needed. and I know they feel the same way. example. using @silent in team chat room weekend during my oncall or I watching team chat weekend from time to time.

### **What do you dislike about working in a team?**

it’s not dislike but something should keep in mind once working in a team that I need keep update which mean more thing to manage. working alone means everything I know I know. no necessary communication. but working in a team over communication is 100% necessary. I mean sometime I have I repeat myself again and again but I found it helpful because team mate might overlooking my post… some time I’m not sure if I’m annoying.

### **What would you do if you were working on a team and, without notice,**  
**a group member left the organization? How would you help the team**  
**adapt?**  

this is unacceptable for a big org but might not necessary true for small org. anything should have 1 owner know well and one has basic knowledge minimum. so in daily work my team make sure we spread work cross team and make sure knowledge shared.

### **How would your former team members describe your project work?**

they all give high peer review for my work.

### **Which of your characteristics make you a better team member? Why?**

I’m not kind of person that insist that I’m on the right side, my solution is best. I willing to listen suggest and made change. and I also willing to adjust my target to coordinate with others if that action will make my colledage or manager looks better. I breaking down big task to small one and give it to the person wanted take it and give good guide line to support them success on those tasks.

### **What do you dislike about working in a team?**

I still remember a person which is 10 years ago. we both work for backend. and he just simply deny his mistake even I how the line of code which cause problem and what solution could be, the line of code on his name per SVN. he just simply deny that’s the problem and ask me find other root cause. I simple ask TL resolve it to avoid argument.

### **Which supporting skills do you think are most important when it comes to leadership?**

It's crucial to say no when necessary. Communication is key to understanding context and requirements. Saying no can help provide clarity. I encourage junior developers to say no if they lack confidence so that I can provide assistance.

### **If you have personal and team-related responsibilities, which do you prioritize and why?**

Interesting. I don't see it as a conflict. I'll prioritize team responsibilities first, but that doesn't mean I'll sacrifice my personal goals. If I can't align my responsibilities with the team's despite my best efforts, then it's a strong signal I should find another team.

**When there is a disagreement on your team, how do you handle it?**

1. Ensure everyone is on the same page. This doesn't necessarily mean we agree on everything, but we should at least agree on the context of the argument. This might involve one-on-one discussions, message chats, or anything that could help.
2. Try to understand the root cause of the argument and look for a win-win situation. Are there alternative solutions that could satisfy both parties? Sometimes, others' suggestions are simply better than mine, and in those cases, I just accept them. If I believe I'm right, I typically have evidence to back it up, like A/B testing results or proof of concept code.
3. Accept the fact that sometimes I have to give up and do the best I can. For example, once at Facebook, I proposed helping another team for two months on a project to remove legacy code from their codebase. A joint teamwork would be great, but the manager of the other team refused and wasn't willing to remove the legacy code by themselves. After several back-and-forth meetings, one engineer told me that the manager was using this as an argument to ask for more headcount, creating a deadlock for us. I informed my manager that the project I was working on was blocked for this reason.

**If a team member is underperforming, what steps do you take to improve their performance?**

I'm not a people manager, so I don't have direct authority. Usually, in my team, I assign different tasks to see if any of them excite individuals. This approach helps me identify each person's strengths.

**8. Tell me about a time when you declined an opportunity to lead**

I was tasked with leading a project that required integrating a real-time streaming library into Oculus. Given that more than 50% of the project was unfamiliar territory for me - including the use of C++, the Oculus platform, and the Oculus organization - and the lack of support from Oculus, I decided to decline.

**What do you think is most important in creating a positive culture**

Provide feedback honestly and promptly. If I notice improvements, I'll address them as soon as possible and offer suggestions where needed. When achievements are made, even small ones, I'll give positive feedback and public recognition.

  

## leadship

new api. what’s app adoption

  

## new API

category **leadship. conflict. planning. teaming**

## situation

1. multiple API existing. hard to maintain because developer following examples sometime and using legacy stack we want to deprecate.
2. I don’t know the details of legacy code well because it’s inhericate from teams not exist anymore.
3. no monitor for those API. I don’t know if it break or not

## task

1. make it maintainable for a small team. we only have 4 developers back then.
2. no regression, no existing code should break.
3. minimum coordinate from production team because they might not have resource do it with me together.
4. find an API which is possible port all existing code into.
5. Instagram generic API. its a task based design that not only for data access but almost all operations. in short it’s a infra that create a task. put to a eventbus. then right consumer pick it up and do the following work.

## action

1. Touch with team and sister team sell the propose see if any strong objection. start design doc to describe what I want to archive and what benefit of doing it. give the API in my mind and collect feedback. create POC code collect comment.
2. Adding fleetbeacon to existing API if possible
3. find all useser cases from database, make sure I don’t case left behind. this help identify.
4. using stragey that not change call site interface first but create adaptor first. validate all possible scenario covered by the new API and show the evidence to teams.

## Result

1. Have an API which agreed cross teams will be used in new few years.
2. about 50 usecase migrated into new API and c++
3. Identified 10+ usecase that actually violate the security agreement and should be rewrite before adopt to new API.
4. Include the migrated usecase to health monitor.

## conflict

  

## portal room feature failed.

## categories

pressure. team work. problem solving

## situation

A room developer report that their notification not working. this is production and user don’t see who is online. they start to do production rollout and found this issue.

## task

They are using a legacy mqtt network protocol which not allow point to local sandbox do debug.

I’m rolling out Android facebook lib weekly and portal share the code base. The issue might exist for a long time and they just realize that problem either due to different merge cycle or noone pay attention to it before. I I don’t have not log track could tell me exact time this happening so hard to link this to specific rollout cycle.

hard to reproduce. the testing need setup many accounts and the accounts need specific features to testing.

## action.

1. $et up the goals, goal 1. have agreement of new API format. 2. rollout new API
2. confirm if this is isolated issue or crossing use case. is it portal only or crossing all android platforms
3. the issue is isolated to this use case then it must be something specific to it but I don’t see the caller doing things wrong.
4. reproduce issue myself. check network if any clue.
5. read their code carefully and found they are doing something strange that token. simple thing in android that you are log in user have your token. at any given time only on log in user could using the app. but portal in this case allow multiple login same time that the root cause.
6. this is kind of conflict with the new API, the new API don’t allow user set access token instead read from context. so add a adapter for portal lib allow it adding access token.

## result

1. the room deployed to production on time.
2. problem fixed without change the new API design.
3. the fix isoluated in the portal device because it’s the only one having those multiple login user live behavior.

  

  

## What’s app adoption

Leadership. Planning. Problem-solving.

## Situation

WhatsApp wanted to start using GraphQL as their default metadata access protocol. They only had a few use cases which involved hardcoding endpoints and data processors. There was no code generation.

## Task

WhatsApp was not using the Facebook stack or the same repositories, with tight privacy checks in place.

1. By law, we couldn't access the WhatsApp code base.
2. WhatsApp was not using Mercurial, but Git.
3. Instead of Buck, WhatsApp was using the default build process with Gradle.
4. WhatsApp was not using C++ on the mobile side, only Java.

## Action

1. Met with the client to collect requirements. They might not have known what was available in our toolbox or which tools met their requirements. Defined the scope and listed a few options before proceeding.
2. Based on client feedback, suggested that the best short-term option was not our latest client library. It required C++ and several other C++ libraries. The reason for reducing C++ dependencies was that Facebook and Instagram used a custom NDK (Native Development Kit).
3. Defined the scope of how I could assist. Made it very clear what we wouldn't do and denied the support request, providing clear reasons why we couldn't offer the support they expected. Due to the nature of WhatsApp's code sharing, I provided a basic workflow, including how to create a jar from the Facebook repository, how to copy the jar to the WhatsApp repository, how to import the jar into WhatsApp Android, and how to build their client app with the jar.

## Result

By the end of H1, WhatsApp delivered their first use case in production.

  

## Nexus sunset

Nexus is legacy fanout framework. related

  

## Facebook migrate to c++ shared lib

category **planning. teaming, change direction**

## situation

We are a small team supporting Facebook, Instagram, and Oculus 2 platforms, with more platforms on the horizon. The team decided to use C++ to share code between iOS and Android, reducing the effort required to provide support.

I took on the responsibility of migrating the C++ implementation on the Android platform.

## Tasks

1. This was a significant change, which meant there was no room for error. Usually, I act as a gatekeeper to toggle new features. If something goes wrong, I can revert to the legacy code, but that was not an option here.
2. There were many moving parts. About 250 call sites were changing their code daily. A rollout might find an issue, and the next release could see a regression. It may or may not be related to the library change, but I still needed to go back and check. However, we only have 15 days of logs due to privacy restrictions.
3. We have a legacy API that does not support all the new features of the new library.

## Actions

1. I decided to introduce a new interface to replace the legacy one for a few reasons.
    1. Support for tokens. Tokens are better handled than the old method-based Service interface. The Service API became bloated due to different clients having various requests such as service.cancel, service.resubscribe, and service.suspend(id) without an id.
    2. The new API exposes less of the internal implementation. The legacy one exposed a lot of internal details that were only meaningful to the GraphQL client team, like logs. However, it exposed clients to some unnecessary dependencies, which backfired, making it difficult for us to refactor our code.
2. I tried to minimize the risk.
    1. First, I changed the generated code but still used the legacy call stack. As the legacy call stack didn't understand the format of the new generated code, I added a shim/adapter layer. This layer made the new generated code produce a legacy format payload in JSON, allowing me to continue using the legacy call stack. If anything went wrong, it would be due to the new code generation or my adapter, but not the legacy call stack as it hadn't changed.
    2. I gradually changed the use cases, one by one. I communicated with each use case's owner before and after modification. I waited four weeks after migration before considering it safe to move on to the next step.
    3. I started to introduce the new interface. The new interface had two implementations: one going to the new C++ library and the other reverting to the legacy stack, controlled by the gatekeeper.
    4. I monitored traffic and health and performed troubleshooting as needed.

## Results

1. I migrated about 250 call sites in 12 months.
2. I deleted all old APIs and dependencies, freeing up about a 40K budget for the team.
3. The new API design inspired and initiated conversations about it once I started working on an Instagram account.

  

# conflict resolve decision tree

1. Ensure smooth communication with no misunderstandings. If the other party's point is unclear, ask for clarification. Make sure everyone understands the context and goals of the discussion.
2. Identify any root causes that might not have been addressed. Aim for a win-win solution and prioritize the concerns of others. When discussing technical issues, code proofs, log monitoring, and A/B test results can facilitate the discussion.
3. Recognize that you might not always be right. The Eligibility team introduced the GCP Secret Manager, a promising yet unadopted technology within the company. I hosted an ARB to share this with everyone. However, feedback highlighted several concerns from other teams, including the DevOps team, which the Eligibility team had not initially involved. I suggest that we genuinely need a unified solution.
4. If you encounter a roadblock, consider alternative approaches or adjust your goals. Recognize your limitations and strive for the best outcome for your team.

example:

new API design. facebook realtime api introduce.

failed example. combine team on support oculus

  

  

# facebook project

## migrate graphql realtime lib to c++

why: maintain 2 split ios and android lib start to difficult to support because for entire fb. only 2 android and 2 ios developer support realtime feature.

we need do oncall, development, addiing new feature. so more shared code, more common knowledge shared.

  

### challenge

- on production publish. no staging testing, code deploy every week to production. the room for mistake is small
- long development time range. entire project last almost 2 years. the tech stach changed a lot compare between we start the project to the final development.
- a lot of stakeholder involved. so we need client buy out our new design. sibling team change the tech stack.
    - for example . we were using mqtt but transfer to how grow connection lib that base on websocket. one connection handle all topics…
    - the code generation switch from fb only lib to a new code gen which light weight(smaller code footprint, not remove support cache by default, and new id (smaller id str and cache key if necessary)
- jni is painful to deal. the code generated and the api we exposed all base one jni which is painful to deal with.
- my role in this process
    - android implementation. which include jni glue code and java interface. c++ done by ios developer because they know ios better and ios has less user than android. about 9:1 global as far as I remember
    - adding fleetbeacon to instagram, fleetbeacon is tools trigger a graphql realtime subscribe, publish a message to the self created topic, close topic. randomly at the time production subscription triggered, fleetbeacon will trigger few matrix be record, such as how long it receive the self published message. how long topic created, how long the publish message received by server… server 2 purpose, 1. give team early warning if regression happening. 2. a/b testing compare legacy lib and new c++ lib.
    - migrate facebook realtime usecases
    - migrate portal usecases
    - support instagram usecase
- memable challenge
    - regression on fb migration. don’t know the reason. happen during introduce new websocket lib. take about 6 months realize that if both websocket lib retry and our lib retry turned on together, we see regression.
    - portal not working. Portal is actually base on android knernal but one big difference is mobile phone only allow one active user login, portal allow multiple active user because it’s possible a conference room has multiple user, or homeoffice both wife and husband share same portal. I implemented a new subscription manager for portal. instead of log out at the time switch user, keep the subscription active. the previous programmer using a mqtt hack handle the situation but it’s no longer available.
    - propose and implement shadow traffic in android before deployment. the difference between shadow and fleetbeacon is fleetbeacon will unsubscribe right after first publish or timeout, but shadow traffic will always on till the trigger subscribe off. the selection of trigger subscription are controller in real time config and gateway.
    - monitor and regressively deploy. have been through
        - regression due to retry
        - regression due to the replacement mqtt. in the very beginning I’m taking blaming because the internal tools and the a/b testing indicate it’s my rollout issue, the regression group perfect match the deployment group I’m using and it’s barely wrong. after run the different query and compare a/b testing result with gateway, I found it’s also matching the timeline of change in a websocket lib rollout parameter which is not guard by gateway. and suggesting turn the flag off on pre-release environment the regression is gone.
        - client don’t want to change. I always notify my user in advance that I”m start rollour their usecase and let them know I’m going to change their code. 1 for code review 2 need their support to monitor their own health matrix if any regression. a team’s manager just refuse we change their code and refuse support the migration, they actually know the problem we are trying to resolve and they actually bother by the issue we are trying to resolve(cache), met few times and no progress until I personal met one of their developer who join the new team . he told me that manager using this case as the reason to ask more head count and if we resolved the problem. my solution that coope with sibling team and decide this is company level project, it’s mean a lot to few infra teams and we moving forward without permission from the manager, I just tripple the monitor on this specific usecase to avoid give execuse manager yelling at my team and myself.
    - breaking change deploy, the code generation could not co-exist. so it’s breaking change. deployment is huge pressure. detailed testing and close monitor before the code deployment(2 weeks windows)
    - facebook and integration app size limitation. facebook we asking for a 6 months extra budget allow some code co-exist. IG I working with code generation team and python retire team(ig using python backend) to remove many dead code from ig bot gain extra budget. and I also implemented a method that remove some static resource(images) from deployment (brushes as far as I remember) to remote loading.

  

  

  

# system design pattern

## load balancer or router → lead server → follower server

  

  

  

## data → middle storage (kafka) → data stream (flink) → specific purpose storage db (postgress or cassandra…)

## redis not only a cache. it could be a data store as db for fast read/write if not complex query needed. like score of an user.

### distribute system pattern

v[ideo link](https://www.youtube.com/watch?v=nH4qjmP2KEE)

- circuit break prevent cascading failures, stop request for a failed service and wait it to recover
- cqrs command query response. split db into write db and read db is this kind of pattern, useful at write and ready has different character and performance requirement
- event source. like account book keeping. keep complete history of system for later audit and debugging
- lead election. zookeeper ensure only one node doing special task. like the node responsibility to decide the which sub node handle the task
- pub/sub async produce and consumer and decouple pub ans sub
- **sharding,** cassandra a log all distribute data save locally and

## choose database

go to chat room, reddis asking question, investigate as much as possible new feature and see if poss,matrix focus on peak and extream matrix, average might not good candidate

  

## api gateway

auth and apply security policy

load balancing and circuit breaking

protocol translation and service discovery

monitoring logging analystics aqnd billing

caching.

  

workflow

client send request(rest, graphql

api-gateway validate parameter

api gateway check headers for auth and security policy(deny access…)

access rate check maybe

using service discovery to locate the service to handle the rquest by path matching, header…

maybe transfer call to anotehr protocol like grpc

return the response to caller.

  

## redis 5 usage

rate limit coordinate

distribute lock

acqurie lock with a key

if the key was not already set,

the setnx command return 1(1 is client id)

once client finish operation, delete the key

if key already hold, return 0 indicate someone alrady held the key

  

  

# examples

## distribute message queue

## clarify scope and requirements

- A publisher can send a message to a topic.
- Multiple listeners can subscribe to the topic and automatically receive messages once the publisher sends them.
- A listener can retrieve old messages using a given offset.

## size of the requirements

- How many messages are sent per day?
- How many active topics are expected?
- What is the average size of a message?
- Will the messages include special content, such as images or videos?
- How long should the message be retained?
- What is the target throughput?
- Am I missing any key features?

  

high throughput

high scalable

persistent for history.