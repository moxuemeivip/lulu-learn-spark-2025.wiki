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


