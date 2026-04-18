  

tbw.

  

work challenge in bigger scope that

1. find out double retry and find out regression due to other team change. this is small scope not big enough for staff
2. drive api migration. xfn so this is staff level. combine interest.

  

Data is managed according to each organization, with each record ultimately linked to a unique organization ID. The data cannot be accessed accidentally if the organization ID doesn't match.

  

algorighm

inverted index [https://blog.devgenius.io/what-is-inverted-index-and-how-we-made-log-analysis-10-times-more-cost-effective-with-it-6afc6cc81d20](https://blog.devgenius.io/what-is-inverted-index-and-how-we-made-log-analysis-10-times-more-cost-effective-with-it-6afc6cc81d20)

  

Two queries are identical if they use identical words and the count of each word is identical.

  

- [ ] [https://www.1point3acres.com/bbs/thread-960515-1-1.html](https://www.1point3acres.com/bbs/thread-960515-1-1.html)
- [ ] [https://www.1point3acres.com/bbs/thread-960726-1-1.html](https://www.1point3acres.com/bbs/thread-960726-1-1.html)
- [ ] [https://www.1point3acres.com/bbs/thread-959080-1-1.html](https://www.1point3acres.com/bbs/thread-959080-1-1.html)
- [ ] [https://www.1point3acres.com/bbs/thread-985993-1-1.html](https://www.1point3acres.com/bbs/thread-985993-1-1.html) design

Looking forward to meeting you on Thursday.

## leecode

- [x] [https://leetcode.com/problems/connecting-cities-with-minimum-cost/description/](https://leetcode.com/problems/connecting-cities-with-minimum-cost/description/)
- [x] [https://leetcode.com/problems/maximum-vacation-days/description/](https://leetcode.com/problems/maximum-vacation-days/description/) 但follow-up把我卡住了要求在最大化同时最少化飞行次数有个edgecase一直过不去：
- [ ] [https://leetcode.com/problems/reorder-data-in-log-files/description/](https://leetcode.com/problems/reorder-data-in-log-files/description/) source [https://www.1point3acres.com/bbs/thread-1039756-1-1.html](https://www.1point3acres.com/bbs/thread-1039756-1-1.html)
- [ ] [https://leetcode.com/problems/remove-sub-folders-from-the-filesystem/description/](https://leetcode.com/problems/remove-sub-folders-from-the-filesystem/description/)
- [x] [https://leetcode.com/problems/coin-change/description](https://leetcode.com/problems/coin-change/description/) 换硬币建议直接从大到小直接遍历followup就是leetcode那个DP的题问你怎么优化给定的硬币如果不一样了能否从大到小继续这样做等等 第一题是换硬币刷题的时候以为要用dp结果看到题发现只用普通的遍历一遍就好了followup：ed 本来我疯狂输出dp和bfs但是他拦住了我说是没那么复杂意思就是直接从大到小遍历下硬币数组即可
    - [ ] 找钢镚简单greedy12525找33就从大到小return每个钢镚的数[3011] [https://www.1point3acres.com/bbs/thread-958542-1-1.html](https://www.1point3acres.com/bbs/thread-958542-1-1.html)
        
        ```JavaScript
        staticList<Integer>[]memo;
        publicstaticList<Integer>minCoinChangeWay(inttarint[]coins)
        {memo=newArrayList[tar+1];
        returndfs(tarcoins);
        }
        private static List<Integer>dfs(inttarint[]coins){
        List<Integer>res=newArrayList();
        if(tar==0)returnres;
        if(memo[tar]!=null)returnmemo[tar];
        intmin=IntegerMAX_VALUE;for(intc:coins){if(tar>=c){List<Integer>next=dfs(tar-ccoins);if(nextsize()<min){min=nextsize();res=newArrayList(next);resadd(c);}}}
        ```
        
- [ ] [https://leetcode.com/problems/coin-change-ii/description/](https://leetcode.com/problems/coin-change-ii/description/)
- [ ] 1坐标系线性拟合补丢掉的坐标点那题 令牌桶那个题(bugfree一把过)
- [ ] 给一个文件夹目录“/home”“/home”里存有几个文件夹和几个文件每一个文件file都有一个size大小求根文件夹目录的总size, 题目连Fileclass和Directoryclass的inheritance都给摆好自己添点啥方便自己的member或者function也允许testcase也写好了
- [ ] 12树DFS遍历求和节点路径最大值followup就是问你如果树变成了图怎么办
    
    - [x] [https://leetcode.com/problems/minimum-path-sum/description/](https://leetcode.com/problems/minimum-path-sum/description/)
    - [x] [https://leetcode.com/problems/path-sum/description/](https://leetcode.com/problems/path-sum/description/)
    - [ ] [https://leetcode.com/problems/path-sum-ii/description/](https://leetcode.com/problems/path-sum-ii/description/)
    - [ ] [https://leetcode.com/problems/binary-tree-maximum-path-sum/description/](https://leetcode.com/problems/binary-tree-maximum-path-sum/description/)
    - [ ] [https://leetcode.com/problems/string-matching-in-an-array/description/](https://leetcode.com/problems/string-matching-in-an-array/description/)
    
      
    
- [x] 第二轮四轮电面1Hcoding*2+1Hsystemdesign+1HDeepdive建议能拆开两天就两天面连续4个小时有点累的,stringmatch地里一模一样的题d3revert forward index也是地里一样的题,A场Star模型+自己准备一个自己做的比较复杂的项目
    - [ ]
- [ ] 第一轮Coding之前面经看到过的LogandQuery题：给一组strings开头可能是"L:"or"Q:"如果是Q就是query后面会跟一组words比如“Q：helloworld”;如果是L就是log后面同样会跟一组words比如"L:h ihello world"写一个function读入这组strings如果是query要register不同的query并给他们assign一个qid如果是log找到match的queryqid并print出来Input example:["Q:helloworld""Q:datafailure""Q:worldhello""L:helloworldwehaveadatafailure""L:ohnosystemerror”"Q:systemerror""L:ohnosystemerroragain"]Outputwouldbe:["Registeredq1""Registeredq2""Registeredq1""Logq1q2""Log""Registeredq3""Logq3"]注意有几个trickypart1query里面的单词顺序不管只要有一样的setofwords就算是一样的query但是单词出现次数要管比如"helloworldworld"跟"hellohelloworld"是两个不一样的query2log里面也是顺序不管但是单词出现次数要一致
- [x] 第二轮Coding简单版LC408就是给一个word和一个pattern, pattern里有数字如果看到数字就matchword里的几个字符这题有3parts1如果数字只是一个digit：word:data [https://www.1point3acres.com/bbs/thread-1007613-1-1.html](https://www.1point3acres.com/bbs/thread-1007613-1-1.html)
    - [x] [https://blog.csdn.net/qq_29051413/article/details/108846427](https://blog.csdn.net/qq_29051413/article/details/108846427)
- [ ] [https://leetcode.com/problems/insert-interval/submissions/1235292949/](https://leetcode.com/problems/insert-interval/submissions/1235292949/)

  

- [ ] **[https://algo.monster/liteproblems/271](https://algo.monster/liteproblems/271)**
- [x] 12轮都是coding一个是带数字字符串的match一个是挺不清晰的一个题感觉是read4那个题withbuff 就是给(x1y1)(xnyn)然后有些点的间距不符合要求有丢失的点需要你补上那些点感谢 ! learn sin cos
- [ ] 两个题第一个是换硬币leetcode 322变体要求输出每个硬币用了多少个的数组而不是总和
- [ ] [https://leetcode.com/problems/reconstruct-itinerary/description/](https://leetcode.com/problems/reconstruct-itinerary/description/)
- [ ] 第一题是一个文章的段落需要找到重复的单词的总数比如段落里apple出现了5次那么apple重复的次数就是4google出现了3次
- [ ] 有一个数据流会进来一些tags比如['apple facebook google', ‘banana facebook' 'faceboo k google tesla' , 'intuit, google, facebook']然后有一个filterlist根据filterlist输出这些Tags的补集比如filterby['apple']那么return['facebook''google'](只有第一个里面有APPLE）比如filterby['facebook''google']那么return['apple''tesla''intuit']需要highperformancefilter这个题挺奇怪的到现在我也不知道它正确解法是什么当时写了 CacheFollowup是怎么更好的index这个hashmap(Key是啥Value是啥）这一论是深入讲解一个以前做过的Project从设计到实现到合作都问问的挺深的建议一定要是自己做过或者drive过的3Value(akaBehaviourround):（PASS)中年白男director各种behaviourquestions轰炸不过准备过几个常用例子就不怕

  

  

  

  

# system design

- [x] design mint.com, 数据量很大的话该如何优化 high performance filter systemdesign:designmintcom主要功能是连接bank account可以制定budget design mintcom不要求做notification只需要track spent
- [x] flightn otification system就是可以讓用戶訂閱想要的機票折扣時會通知, 印象中是查和存pricedata那里的scale,FlightTicketDiscountNotificationsystem要多确认需求能简化不少设计不能发重复的deal只发邮件notificiation不用考虑多个航程转机的细节也不用考虑discount怎么来的有一个推荐系统直接给定discount大家一定注意时间把重要模块讲清楚, Notification本身要用到messagequeue加cache避免highQPStoexternalflightAPI要考虑flight价格变化速度等等很多divedeep的点, 题目也是以往面经题目让你设计一个flightticketdealsemailnotificationsystem要求1不能发重复的deal2如果有新users加入且subscribe了他想知道的目的地的deal之前发过的no‍‍‍‌‍‍‍‍‍‍‌‌‍‍‍‌‌‍‍tification也需要发给他. databaseconnection, 那这个十分钟有10billion的deal也太为难人最开始有说好这个scale吗🥲🥹
    - [ ] )user subscribe to a discount topic
    - [ ] every discount have it’s own topic
    - [ ] the topic name could follow a pattern(tbd) so instead of subscribe to single topic, user could subscribe to multiple pattern.
    - [ ] a server side agent should running to represent an user. the agent backed by a db 1. remember the preference of user regarding discount, this could finner fillter the discount, 2 keep the track if a discount already sent to user.
- [x] 要求设计一个系统可以通过用户的银行消费记录分析出用户在某类消费的数量和价值等信息,主要是分类整合用户信息……讨论metric设计api/MQdb（我自己的设计是单独一个db存每一条action的log但感觉这个应该是不需要的）如何监控这个系统正常运行（我当时有点慌只想到了heartbeatzookeeper欢迎大家补充）
- [ ] youtube. drive the design.
- [x] A system to detect if someone shares your photo, ML model for facial detection
- [ ] >>user authentic‍‍‌‌‌‌‌‍‍‍‌‌‌‍‍‍‍‌ation怎么做如何使用authentication token和refresh flitoken

  

# past project

# behavior

就是不经意间的bq常见问题：组内组外协调队员犯错或不同意见遇到的困难se

- [ ] [https://www.hrloo.com/news/38488.html](https://www.hrloo.com/news/38488.html)

whychangecompanywhydatadogprojectdeepdive

- [ ] how to handle conflict. depends on the type of conflict and the root cause of conflict.
- [ ]
    
    - [ ] some no big deal. I’ll just let it go with whatever people wanted as long as it’s agree cross board. for example code style. I really think it’s silly debate on code style, as long as team agree on a style I’m good. because it’s just convention we make sure we are not waste time on small thing.
    - [ ] first make sure I understand what we debate about, that’s including understand what people saying and what people didn’t say. for tech related debate, I usually first figure out who is key stakeholder(ig) introduce **graphql example(they want python solution, graphql is not their favor, no python code gen for them) tbd. python code gen vs php code gen.**
        - [ ] setup meeting understand what’s their requirement. if the requirement could be resolved, is there alternative solution. can we change from our side make it win win
            - [ ] example. with sibling team together, in IG, reduce the app size before we got budget. code generation team need put their framework into ig android , we need put our new c++ lib into IG android. so we worked together remove tone of legacy code. I myself using a dynamic image load (small brush to polish image) instead of dynamic images. we reduce some side + code generation team’s budget and deployed to ig.
        - [ ] just do whatever I have to do. it’s a user case of notification that in game channel like emoji. we info product team own the product that we are plan to replace lib. and they simply says no, we don’t want you do that which super suprise me. setup meeting few times say, show the a/b test result that benefit of it but their push back very strong. their manager even used F word in one of meeting says how much he don’t care… we decide rollout, create specific metrix on that usecase, extra gatekeeper… make sure nothing broken. do manually testing regullay. I finally got answer why their manager push back so hard from an engineer who transfer to another team. they know performance is not ideal, that’s the one of main reason request head count for team.
    
    do my personal investigation.
    
    as an IC, most is technical debate is tech side. try to do investigation in advance even before haveing debate. using monitor tools such as datadog or ab testing tools to gather data. regression on network.
    
    determine a common goal
    
    find out win win situation. what’s the target of other side of this half, is there possibiltility line up our goals?
    
    code generation[add my extra work, but it boost my proposal on new api and get budget from ig]
    
    settle on a aolution.
    
    ### **6. Settle on a solution**
    
- [ ] how I approach and design a project
    - [ ] make sure I know who is major stakeholder in the room. maybe there are many people sit in the room but figure out who is decision maker. not about policitl but to avoid ambitious on design decision
    - [ ] communication. make sure all stakeholder on the same page on functionality requirement.
    - [ ] favor fast development. gather feedback as early as possible.
    - [ ] weight of key elements of no functional requirement. 1. cost, 2. team capability (vivi health). 3. deliver time?,
- [ ] times work in a team.
    - [ ] build up trust relationship. make sure teammate knows I’m a reliable resource.
    - [ ] know how to say no and don’t hesitate say no. wrong expectation could not met worst than say no in advance. in another word, once I said yes, deliver it, because it might jeopardize others work entire half.
    - [ ] a lot of talk about cross functional, make sure make manager and other people looks good in my work. shout out if any help received. less objection received. after all, I just wanted my worked could publish and see the result.

  

  

## system design

- [ ] 面试是在zoom上进行的自我介绍后问了15分钟的BQ最有挑战的project有followupquestionshowtoscale
- [ ]
- [ ]
- [ ] 系统设计：FlightTicketDiscountNotificationsystem要多确认需求能简化不少设计不能发重复的deal只发邮件notificiation不用考虑多个航程转机的细节也不用考虑discount怎么来的有一个推荐系统直接给定discount大家一定注意时间把重要模块讲清楚2Coding1：几乎是面经里的HighPerformanceFilter有incomingstream有filterlist根据filterlist输出tags的补集实际题里是metricslog所以有一些分割符号需要处理不仅是像之前面经里的逗号那么直接总体思路还是invertedindex没问题广告简化版的Encode

flight discount

design youtube

  

experience轮详细问我之前的一个项目让我画了这个项目的架构systemdesign轮是设计mint.com

都是面经里的题第一轮电面的面试官是个美国小哥问了我两题第一个是文章段落找重复单词总数第二个是直线上补齐缺失的点面完以后很快HR通知virtualonsite

  

要求设计一个系统可以通过用户的银行消费记录分析出用户在某类消费的数量和价值等信息一开始搞错重点了想着要考设计payment这些结果说到一半面试官建议就把我们当做一个3rdparty就好具体payment部分不用关心主要是分类整合用户信息……讨论metric设计api/MQdb（我自己的设计是单独一个db存每一条action的log但感觉这个应该是不需要的）如何监控这个系统正常运行（我当时有点慌只想到了heartbeatzookeeper欢迎大家补充）第二轮bq：一个director面得第一个proj大概聊了半个小时具体除了很多细节技术和我的职责就是不经意间的bq常见问题：组内组外协调队员犯错或不同意见遇到的困难selfmotivation后面时间不太够了有大概花了10min聊了聊其他的项目和我喜欢和讨厌现公司的点

  

- [ ] 题目也是以往面经题目让你设计一个flightticketdealsemailnotificationsystem要求1不能发重复的deal2如果有新users加入且subscribe了他想知道的目的地的deal之前发过的no‍‍‍‌‍‍‍‍‍‍‌
- [ ]

  

  

most difficult project

challenge bring in by new challenge.

new code gen metadata  
for example cache instruction. how to merge cache.  
new mobile side status machine(is connection alive, retry policy because  
in 5 minutes no update, maybe no necessary indicate it's dead, maybe  
it's just no active. heartbeat, should we create heartbeat to every  
user case, we have about 200 use case in android alone)  

we are small team. 2 ios, 2 android include me, 3 dedicate backend, all mobile developer do backend as well, we are  
backend team very begining. because no team willing to support realtime feature so we do it ourself.  

so c++ share using c++ write state machine. retry logic. coordinate pull, server pull and server push mode.  
this code create by ios developer because  

1. ios actually is wrote by c++.
2. ios has small user group. android is about 8 times bigger than ios.

my role is

1. create java realtime api, I wrote jni wrapper. including java dto wrapper. it's painful. jni is painful. basically every c++ code has a java counterpart. even a get method actually go to jni call a c++ instance method get value.
2. rollout all facebook realtime subscription to new lib
3. rollout all portal realtime subscription to new lib
4. write graphql subscription code generation with rust for both ios and android and php(local build id, the build used create by central repo code gen, now generate from local. involve local .graphql graphql dependencies analyst and conflict analyst, reduce merge conflict)
5. support rollout on IG, fleetbeacon and reduce size of original app to get budget and adapter facebook interface to ig android eventbus infrastructure.
6. coodinate debug http2 bi-direction network lib. the server side performance regression.
7. what’s app onboard.

  

challenge

xfn challenge

1. The need for a new API arose due to several reasons:
    - Mapping C++ exceptions through JNI to Java exceptions was complex. A status code, which simply maps string to string, is easier.
    - There was a necessity to align with the iOS API.
    - In the long-term, the goal is to eliminate all four legacy APIs within Facebook. This aligns with the objectives of three team leads and has overlap with the Facebook team supporting the static GraphQL team.

- how to handle it?
    - early post see if any chance other teams (static, code gen, core php) support, who is stakeholder each team make decision.
    - match up with other team stakeholder make proposal, see how to align our requirement and impact.
    - proposal doc, poc implementation regarding how to cover their concern. how to adjust design to match their requirement. keep posting biweekly regarding progress and feedback gathered and how to handle it.
    - alliance with team that has similar requirements, code generate team. help them generate subscription code. work with them on IG. gain the support from them on API redesign because they are very strong on graphql related topic.

After six months of meetings and an additional three months involving management, a decision was made. A compromise was attempted by using a proxy on the old API, but it proved unsuccessful due to incompatibility between new and old classes generated in the process. Hence, an alliance was formed with the code generation team to push the idea forward. Their work benefitted both the static team and the real-time team, simplifying the process.

1. There is often a debate between Python code generation and GraphQL in IG, as there are numerous instances of severity 1 and severity 0 issues each year due to mismatches in the API signature between the front end and back end in IG. We proposed the idea of using GraphQL to replace RESTful and suggested that our code generation could assist them. However, the IG director was of a different opinion. I worked with Josh from the core data team and had a meeting with the IG team lead, who manages the code generation process. We anticipated that it might not work for them due to a lack of resources. Our strategy was not to push, but to keep in touch.

Around 12 months later, they decided to migrate to GraphQL because it aligns with the company's direction.

  

1. give up. one of work has overlap with static api team. and the engineer agree work together to solve in current half but their manage says no, disagree their engineer spend time with us on the project, and turn out he want extra head count which is impossible resolve by my team so we just walking away, still have separated tech path on that feature.

## tech challenge

  

1. Real-time migration is the current challenge. We only have about two weeks before the code is in production. Everyone, including myself, is on call and developing new features. Once the code is out, we can't pull back for the mobile library.
2. We are dealing with a large legacy code base and numerous corner cases. For instance, the portal needs to support multiple active users simultaneously, which is not a common case in all Android apps. Our legacy API has a special case for the portal that creates a portal-specific API with one extra parameter for the user. Now, as we provide a universal API to all Facebook family apps, I've added the portal's implementation of the universal API. The API is tied to the portal's own active user manager. However, there are no documents available and the only way to understand this is by reading the portal source code.
3. We face strict non-functional regulations. Facebook and Instagram app size requirements, for example, are stringent. Directors have budget limits and need to obtain approvals. Facebook's .so loading speed regression alert often results in code reverts. Therefore, understanding the loading order of .so files and moving them around is vital. We also face political issues and have to reorganize C++ code, splitting them into separate dynamic libraries.
4. The tech stack keeps evolving.
    1. MQTT is replaced with an HTTP2 bi-directional streaming network library. Though it's not my field, I am dealing with it as the C++ statemachine works fine on iOS but causes regression on Android.
    2. The new code generator allows the cache layer to be optional and requires less memory. However, it's a breaking change, meaning it's not backward compatible.
    3. The C++ version does not match between WhatsApp and Facebook. We tried a few times and finally gave up. We suggest using a pure Java solution without the listener feature.
    4. C++ code loading is an issue. C++ is packaged into smaller .so files. Everyone wants to put their code into the first loading .so file to avoid dependency issues. However, this slows down the bootup speed. If anyone's commit slows it down to a certain level, the build system will issue a warning and deny the code merge.

To resolve these issues, we need to create enough signals before starting work:

Fleetbeacon and shadow traffic are useful tools. Fleetbeacon monitors all libraries we support, so if any library performs poorly, we know which framework is the problem. Shadow traffic helps us better understand specific use cases and identify any regression even before we migrate.

We heavily use Gatekeeper for A/B testing and group signals.

It's also important to understand the work of other teams and reach out if we think an issue might be caused by another team.

Following these steps will ensure that we take all signals into account.