Catalyst 优化器会使用**第三方的SQL解析器ANTLR**生成抽象语法树（AST，Abstract Syntax Tree）。  

ANTLR 最初是诞生于学术界。  

# 🎓 ANTLR 的起源  

ANTLR 的最初版本是由 Terence Parr 博士在 普渡大学 攻读硕士学位时创作的。它最早的名称是 PCCTS (Purdue Compiler Construction Tool Set)。

因此，它的“发明组织”是普渡大学，而核心人物是 Terence Parr 教授。它是一个学术研究的产物，而非公司项目。

# 🔗 与微软 SQL Server 的关系

ANTLR 与微软 SQL Server 的底层组件没有直接关系。

1.  独立的开源项目：ANTLR 是一个独立的、开源的语法解析器生成工具，由 Terence Parr 和社区维护。
2.  不同的技术栈：微软 SQL Server 使用的是其内部自研的数据库引擎和查询处理器，其底层技术是闭源的，并不依赖 ANTLR。
3.  应用场景不同：虽然像 Apache Spark 这样的开源大数据处理框架使用 ANTLR 来解析 SQL 语句，但这属于开源社区的选择。ANTLR 是一个通用工具，而非任何特定商业数据库产品（如 SQL Server）的一部分。  

# 🔗 Azure Synapse Analytics（特别是其核心组件 Synapse SQL，包括专用 SQL 池和无服务器 SQL 池）使用的是微软自研的底层引擎，而非 ANTLR。  
虽然原理上都遵循经典的数据库编译原理（词法分析 -> 语法分析 -> 逻辑优化 -> 物理执行），但在具体实现工具上，Synapse 与 Spark SQL 有着本质区别。
## 1. Azure Synapse 使用的引擎是什么？
Azure Synapse SQL 的底层引擎主要基于微软内部的 SQL Server 引擎技术（特别是 MPP 架构的衍生版本），并针对云原生和分布式场景进行了深度改造。
控制节点 (Control Node)：这是 Synapse 的“大脑”。当你提交一个 T-SQL 查询时，连接首先到达控制节点。
分布式查询引擎 (Distributed Query Engine - DQP)：控制节点内部利用 DQP 引擎来解析、优化和协调查询。它负责将你的单个 SQL 查询拆分成多个可以在计算节点上并行执行的任务。
计算节点 (Compute Nodes)：负责并行执行由控制节点分发下来的任务（读取存储、计算、排序等）。
关键点： 微软的 SQL Server 和 Synapse 使用的是其内部自研的 T-SQL 解析器和优化器，这套技术源自 SQL Server 的核心代码库，而不是像 Spark 那样使用 ANTLR 作为开源解析器。
## 2. 原理是否与 ANTLR 类似（Syntax Tree, Logic Plan, Physical Plan）？
是的，原理是完全一致的。 无论是 ANTLR + Spark 还是 Synapse，只要是处理 SQL 的系统，都遵循编译器的基本流程。虽然底层工具不同，但处理阶段的逻辑非常相似：  

<img width="1400" height="550" alt="image" src="https://github.com/user-attachments/assets/a5918d10-4da3-42b8-989a-87139fa98571" /><br>

# 总结
* 工具不同：Spark SQL 选择了开源的 ANTLR 来做第一步的 SQL 文本解析；而 Azure Synapse 使用了微软自研的 T-SQL 解析器（源自 SQL Server）。
* 原理相同：两者在底层架构上都**遵循 “解析 -> 绑定 -> 优化 -> 生成执行计划” 的流程**。Synapse 中的 控制节点 承担了 Spark 中 Driver 的角色，负责生成分布式执行计划。

所以，我们可以把 ANTLR 看作是一个“工具箱”，Spark用这个工具箱自己搭了一座桥（SQL解析流程）；而微软则是直接使用自家的重型机械（SQL Server 引擎），直接在Azure上铺了一条高速公路。虽然工具不同，但造桥的基本物理原理（力学）是通用的。



