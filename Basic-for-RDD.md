[parallelized](https://spark.apache.org/docs/latest/rdd-programming-guide.html#parallelized-collections)
<img width="1390" height="379" alt="image" src="https://github.com/user-attachments/assets/9c43668a-52d8-448a-83ab-25a2b4b8b1dc" />

[创建 RDD 的典型方式](https://time.geekbang.org/column/article/418079)

<img width="720" height="266" alt="image" src="https://github.com/user-attachments/assets/d6370e3b-c76d-4a5b-9407-25f83a00550b" />

Spark(Scala)
```Scala
import org.apache.spark.rdd.RDD

val words: Array[String] = Array("Spark", "is", "cool")
val rdd: RDD[String] = sc.parallelize(words)
```

From above code, where we get the **sc** object?


***

Copilot explaination:

You're diving into a key concept in Spark, and understanding how `sc` (the SparkContext) works is essential.

### 🔍 What is `sc` in Spark?

In your Scala code:

```scala
val rdd: RDD[String] = sc.parallelize(words)
```

`sc` is a variable that refers to the **SparkContext**, which is the entry point to any Spark functionality. It allows you to create RDDs, access cluster resources, and interact with the Spark execution engine.

---

### 🧠 Where does `sc` come from?

In environments like **Microsoft Fabric Notebooks**, **Databricks**, or **Zeppelin**, the SparkContext (`sc`) is **automatically created and injected** into the notebook session for you. You don’t need to manually initialize it.

This is done to simplify development and experimentation. Behind the scenes, the platform initializes a `SparkSession`, and from that session, it exposes the `SparkContext` as `sc`.

---

### 🔗 Relationship between `SparkSession` and `SparkContext`

In modern Spark (especially from Spark 2.x onward), the recommended entry point is `SparkSession`. It encapsulates both:

- `SparkContext` (for low-level RDD operations)
- SQLContext (for DataFrame and SQL operations)

You can access the SparkContext from a SparkSession like this:

```scala
import org.apache.spark.sql.SparkSession

val spark = SparkSession.builder().getOrCreate()
val sc = spark.sparkContext
```

So when you use `sc.parallelize(...)`, you're using the lower-level RDD API via the SparkContext.

---

### ✅ Summary

- `sc` is the SparkContext, used to create RDDs and interact with the cluster.
- In notebooks like Microsoft Fabric, `sc` is pre-initialized for convenience.
- `SparkSession` is the modern unified entry point, and it contains `sc`.


***

Most Use Case for the parallelize is Small data size RDD create from Driver.


***

The commonly used for big size RDD is API like SparkContext.textFile to create RDD from external data source.

```Scala
import org.apache.spark.rdd.RDD 

val rootPath: String = "Files/rawFiles"
val file: String = s"${rootPath}/wikiOfSpark.txt" 

val lineRDD: RDD[String] = spark.sparkContext.textFile(file)
```

***
The most used Map() RDD

```Scala
val cleanWordRDD: RDD[String] = wordRDD.filter(word => !word.equals("")) 

// 把RDD元素转换为（Key，Value）的形式
val kvRDD: RDD[(String, Int)] = cleanWordRDD.map(word => (word, 1))
```

We can convert it to following version:
```Scala 
// 定义映射函数f
def f(word: String): (String, Int) = {
return (word, 1)
}
 
val cleanWordRDD: RDD[String] = wordRDD.filter(word => !word.equals("")) 
val kvRDD: RDD[(String, Int)] = cleanWordRDD.map(f)

```

注意事项:
map(f) 是以元素为粒度对 RDD 做数据转换的，在某些计算场景下，这个特点会严重影响执行效率

mapPartitions，mapPartitionsWithIndex 多出了一个数据分区索引, 让 Spark 在更粗的数据粒度上去处理数据.

For Example:
<img width="1127" height="320" alt="image" src="https://github.com/user-attachments/assets/ec35719a-f9f8-4a17-aa50-e89befbb511c" />


***
flatMap：从元素到集合、再从集合到元素

```scala
// 读取文件内容
val lineRDD: RDD[String] = _ // 请参考第一讲获取完整代码
// 以行为单位提取相邻单词
val wordPairRDD: RDD[String] = lineRDD.flatMap( line => {
  // 将行转换为单词数组
  val words: Array[String] = line.split(" ")
  // 将单个单词数组，转换为相邻单词数组
  for (i <- 0 until words.length - 1) yield words(i) + "-" + words(i+1)
})
```

<img width="1131" height="401" alt="image" src="https://github.com/user-attachments/assets/d5720ebe-cb7a-4f31-8ec7-9103b470b941" />

The test code from my Fabric Notebook:
```scala
import org.apache.spark.rdd.RDD

var FilePath: String = "Files/rawFiles/wikiOfSpark.txt"
var lineRDD: RDD[String] = sc.textFile(FilePath)

lineRDD.take(5).foreach(println)


var wordsPairdRDD: RDD[String] = lineRDD.flatMap(line => {
     var words: Array[String] = line.split(" ")
     for(i <- 0 until words.length - 1) yield words(i) + "-" + words(i+1)
})

wordsPairdRDD.take(11).foreach(println)
```
result:
<img width="1496" height="860" alt="image" src="https://github.com/user-attachments/assets/661730af-c5dd-4e35-9418-6ab37dd5a88d" />

filter：过滤 RDD

<img width="1397" height="582" alt="image" src="https://github.com/user-attachments/assets/e5b5efe5-2253-407a-ba4b-ed31d6c8b3bb" />










