[learning link 1](https://adr.github.io/)

[learning link 2](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record)

# What's role of architect
Architects usually have experience in roles beyond system design. They might have:

- Been developers and operations team members.
- Worked with customer support teams.
- Developed an understanding of how a system is tested for quality assurance and user acceptance.
- Been through disaster recovery drills or incident responses.
- Been exposed to both incremental and large functional changes in workloads.
- Interpreted specifications and user-acceptance criteria.

# Decision making tree
Following aspects, including supporting evidence from proofs of concept, technology document and guidance. Document the decision with architecture decision record(ADR) 
- [ ] limitations
- [ ] constrains
- [ ] tradeoffs
- [ ] effort
- [ ] reversibility
- [ ] risk

following implementation. communicate and implement all decisions.

# cloud design patterns
Clod based architecture and application design are offen an exercise in pattern recognition. Evaluate a workloads functional and nonfunctional requirements tgo recognize patterns.
## forward thinking
- Growth model, how workload will growth, the pattern of growth.
- Compliance change. proactive measures expected the workload of future.
- region change. consider expand the workload into multiple regions.
- product roadmaps
## patterns

### reliability
### security
### cost optimization
### operational excellence
### performance efficiency


# Pilar
## Reliability
Services must be **resilient** so that it can detect, withstand, and recover from failures within an acceptable time period

### requirement collect
Requirements must cover **user experience**, **data**, **workflows**, and **characteristics** that are unique to the workload. The outcome of **_the requirements process must clearly state the expectations_**. 

#### how to define requirements
- setting targets on indicators(matrix) for core components. define target state  this help detect deviations for the state and long long take it back to target state.
- understand platform promise, gcp, aws. azue. **Consider the limits, quotas, regions, and capacity constraints** the points is they are not same crossing providers
- determine dependencies. whether the workload can operate in absence of those dependencies.

> [!Note]
> resilience vs recovery . 复原能利：预防危机造成全面停工。 恢复（recovery）灾后恢复。


#### ## 考虑复原能力
 - **将位于关键路径上的组件** 与可在降级状态下运行的组件区分开来。
 - **确定系统中的潜在故障点**（尤其是关键组件），并确定对用户流的影响。
 - 正确使用设计模式并模块化设计以隔离故障，**从而构建自我保留功能**
 - **在层中构建冗余，并在各种应用层上实现复原能力。**
 - 旨在实现物理实用工具的冗余和即时数据复制。 还旨在实现涵盖服务、运营和人员的功能层的冗余
 - **过度预配可立即缓解冗余实例的单个故障** ，并缓冲资源消耗失控的情况。

#### 设计时考虑恢复
- **已构建、测试和记录与协商恢复** 目标一致的恢复计划。定义完善的流程。
- 确保可以修复恢复目标中所有有状态组件 **的数据** 
- 在设计中实现 **自动自我修复功能** 。
- 将无状态组件替换为 **不可变的临时单位**。

#### 设计时考虑运营
- 构建可关联遥测**的可观测系统**。监视和诊断是关键操作。 如果某个故障，你需要知道它失败、 **失败时间**以及 **失败的原因**
- **预测潜在的故障和异常行为。** 通过使用优先级和可操作的警报，使活动可靠性故障可见。
- 投资可靠的流程和基础结构，加快会审速度。
- 在生产和预生产环境中**模拟故障**并运行测试。
- 构建考虑到 **自动化**的组件，并尽可能自动执行。
- 考虑 **日常操作及其对** 系统稳定性的影响。
- 持续 **从生产中的事件中学习**。
#### 避免过度设计
- 仅当组件有助于实现目标业务价值时，才向体系结构添加组件。 **保持关键路径精简**。
- 在代码实现、部署和流程中**建立标准**，并记录这些标准。 确定使用自动验证强制执行这些标准的机会， 标准命名约定和代码样式指南，错误信息。
- 评估理论方法是否转换为适用于用例的 **实用设计**
- Develop just enough code
- **利用平台 gcp aws提供的功能和** 预生成资产，帮助你有效地实现业务目标。dependency is an issue then.

[reliability design check list](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist)

## Security

