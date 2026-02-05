# 为什么要有 Unsafe Row?  
对于 DataFrame 中的每一条数据记录，Spark SQL 默认采用 org.apache.spark.sql.Row 对象来进行封装和存储。  
使用 Java Object 来存储数据会引入大量额外的存储开销。  

Tungsten 设计并实现了一种叫做 Unsafe Row 的二进制数据结构。Unsafe Row 本质上是字节数组，它以极其紧凑的格式来存储 DataFrame 的每一条数据记录，大幅削减存储开销，从而提升数据的存储与访问效率。  

下表的 Data Schema：  
<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/30f361ac-2fb8-4680-997c-a4d67d040539" /><br>
用 Tungsten Unsafe Row 数据结构进行存储的话，每条数据记录仅需消耗十几个字节：  
<img width="832" height="300" alt="image" src="https://github.com/user-attachments/assets/7eafc651-902b-4e9b-83c9-545de31e9f69" /><br> 

# Spark SQL 的Tunfsten Unsafe Row数据结构优化，与SQL Server Analysis Service的value compress技术有什么区别？  
这两个技术虽然都出现在大数据和数据库领域，且最终都能提升性能，但它们解决的问题层次完全不同。  
## 简单来说：  
* Tungsten Unsafe Row 是关于 “怎么在内存里摆数据”（内存中的物理表示）。
* SSAS Value Compression 是关于 “怎么把数据塞进硬盘/内存里省空间”（存储空间的优化）。  

## 下面详细拆解它们的区别：  
### 1. 核心区别：解决的问题域不同
Spark Tungsten Unsafe Row (运行时内存管理)  
* 场景：数据正在被计算、被处理时（Runtime）。  
* 痛点：Java 对象有“对象头”等额外开销，且垃圾回收（GC）会暂停程序。如果数据以 Java 对象形式存在，不仅占内存多，计算时还要频繁跳转指针（随机访问），CPU 缓存命中率低。  
* 方案：它把一行数据变成了一块连续的二进制字节数组。  
定长字段（如 Int）：直接按顺序“躺”在数组里。  
变长字段（如 String）：前面放指针（偏移量），后面放真实数据。  
* 目的：减少 GC 压力（变成一个大数组，对象少了），提升 CPU 缓存命中率（数据连续，顺序读取快）。    

SSAS Value Compression (存储压缩)  
* 场景：数据存储在磁盘或内存中（Storage）。
* 痛点：数据仓库中往往有大量重复值（比如“省份”列里几千条“上海”）。
* 方案：编码替换。它不存原始值，而是建立一个“字典”。  
比如：“上海” -> 编码 1，“北京” -> 编码 2。  
原本需要存几十个“上海”，现在只存几十个数字“1”。  
* 目的：极致节省存储空间，从而在读取数据时减少 I/O 带宽压力。
### 2. 直观对比表
<img width="935" height="386" alt="image" src="https://github.com/user-attachments/assets/be00c09d-3e52-4948-a17a-4ba7d80d0478" /><br>

