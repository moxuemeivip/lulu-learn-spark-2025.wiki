# WSCG，Whole Stage Code Generation(全阶段代码生成)  
全阶段，即Stage。   
代码生成，指的是 Tungsten 在运行时把算子之间的“链式调用”捏合为一份代码。   
全阶段代码生成消除了同一 Stage 内部不同算子之间的数据传递，把多个算子融合为一个统一的函数，并将这个函数一次性地作用（Apply）到数据之上，相比不同算子的“链式调用”，这会显著提升计算效率。  

<img width="1118" height="398" alt="image" src="https://github.com/user-attachments/assets/b052dc93-1342-43a4-adae-4c04b4d0c219" /><br>

# Spark SQL的Tungsten Whole Stage Code Generation与Power Query的query folding的区别与共性？  
Spark SQL 的 Tungsten Whole Stage Code Generation 与 Power Query 的 Query Folding 虽然最终都能提升性能，但它们是完全不同维度的技术。
## 简单来说：
* Whole Stage Code Generation 是在运行时为了榨干 CPU 性能而做的执行策略（怎么跑得快）。
* Query Folding 是在编译/规划时为了减少数据移动而做的推送策略（让别人跑，我在旁边看）。

## ⚔️ 核心区别：解决的问题完全不同
### Spark Tungsten: Whole Stage Code Generation (全阶段代码生成)
* 场景：数据已经加载进内存，开始计算了。
* 痛点：传统数据库的“火山模型”（Volcano Model）每处理一行数据就要做很多次函数调用（next()），这会产生巨大的虚函数调用开销，且 CPU 缓存不友好。
* 方案：拼接与内联。Spark 会把整个查询计划（比如过滤、投影、聚合）融合在一起，直接生成一段高度优化的 Java 字节码。
* 比喻： 原本是 10 个工人每人只做一道工序，传给下一个人（传递成本高）。现在变成 1 个超级工人，一口气把 10 道工序全做完（没有传递成本）。
* 目的：消除虚函数调用开销，提升 CPU 缓存命中率，让计算速度提升数倍。
### Power Query: Query Folding (查询折叠)
* 场景：你还没把数据拉到本地，只是在写查询逻辑。
* 痛点：数据源（如 SQL Server）有几百万条数据，如果先把数据全拉到本地（Power BI），再进行过滤和计算，网络传输和内存压力巨大。
* 方案：翻译与推送。Power Query 会尝试将其 M 语言描述的一系列步骤（如筛选、排序），翻译成数据源能懂的语言（如 SQL），然后推送到数据源端执行。
* 比喻： 你想吃红烧肉。你不自己做（拉数据到本地），而是给超市（数据源）打个电话说：“你帮我把猪肉做成红烧肉再送来”。超市做好了，你只接收成品（结果集）。
* 目的：利用数据源的计算能力，减少网络传输的数据量，提升整体效率。
### 📊 直观对比表
<img width="1056" height="499" alt="image" src="https://github.com/user-attachments/assets/320e41f0-86c7-4c14-ab22-42ab7739b721" /><br>

## 🔍 共性：殊途同归的性能优化
虽然手段不同，但它们都遵循现代数据处理的两个核心优化原则：  
* 减少中间产物：  
Code Generation：通过循环融合（Loop Fusion），避免生成中间的 Row 对象。  
Query Folding：通过逻辑推送，避免传输中间的原始数据。  
* 利用底层能力：  
Code Generation：利用 JIT 编译和 CPU 的 SIMD 指令集。  
Query Folding：利用数据库引擎的索引和并行计算能力。  

# 与Power Query的哪个技术相似？ 
## 🤔 Spark 中与 Query Folding 相似的技术是什么？  
Power Query 的 Query Folding 在 Spark 中最对应的其实是 Catalyst Optimizer 的 Predicate Pushdown（谓词下推） 和 Operator Pushdown。   
* Power Query：把过滤条件推给 SQL Server。  
* Spark：把 WHERE 条件推给数据源（如 Parquet 文件、JDBC 数据库），让数据源先过滤好再给 Spark。  
## 🤔 Power Query 中与 Whole Stage Code Generation 相似的技术是什么？
反过来，Spark 的 Whole Stage Code Generation 在 Power Query 中最对应的应该是 M 引擎的内部优化。  
当 Power Query 无法进行 Query Folding 时（比如连接了两个本地 Excel 表），它必须在本地进行计算。此时，Power Query 的引擎也会尝试优化 M 脚本的执行，尽量减少中间步骤的开销，这在逻辑上类似于 Code Generation（虽然实现方式不同，M 是解释执行的，没有生成字节码）。   

# 总结
* Query Folding 是“偷懒”的艺术：能让人家干的活，绝不自己干（推给数据源）。
* Whole Stage Code Generation 是“拼命”的艺术：活既然揽过来了，就要用最快的速度干完（生成最优字节码）。

