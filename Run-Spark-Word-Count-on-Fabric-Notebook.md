[大数据的Hello World](https://time.geekbang.org/column/article/415209)

<img width="2512" height="355" alt="image" src="https://github.com/user-attachments/assets/84c8e96e-2aec-40f4-8579-58531e5a0f10" />


Uploaded the file to my Lakehouse File like following:
<img width="1592" height="639" alt="image" src="https://github.com/user-attachments/assets/d3e8482c-34c1-4ed5-a32d-c82c987a1dc4" />

Spark(Scala)

```scala
import org.apache.spark.rdd.RDD 

// 这里的下划线"_"是占位符，代表数据文件的根目录
val rootPath: String = "Files/rawFiles"
val file: String = s"${rootPath}/wikiOfSpark.txt" 

//ABFS path
//val fileURI: String = "abfss://geekSpark2025@onelake.dfs.fabric.microsoft.com/wordCountTest.Lakehouse/Files/rawFiles/wikiOfSpark.txt"

// 读取文件内容
val lineRDD: RDD[String] = spark.sparkContext.textFile(file)

// Show first few lines to verify
lineRDD.take(5)


// 以行为单位做分词
val wordRDD: RDD[String] = lineRDD.flatMap(line => line.split(" "))
wordRDD.take(5)

val cleanWordRDD: RDD[String] = wordRDD.filter(word => !word.equals("")) 

// This will remove both empty strings and whitespace-only strings
//val cleanWordRDD: RDD[String] = wordRDD.filter(word => word != null&&word.length!=0&&word.trim.nonEmpty)
//cleanWordRDD.take(6)

// 把RDD元素转换为（Key，Value）的形式
val kvRDD: RDD[(String, Int)] = cleanWordRDD.map(word => (word, 1))

// 按照单词做分组计数
val wordCounts: RDD[(String, Int)] = kvRDD.reduceByKey((x, y) => x + y) 

// 打印词频最高的5个词汇
wordCounts.map{case (k, v) => (v, k)}.sortByKey(false).take(5)
```

result:
<img width="1697" height="466" alt="image" src="https://github.com/user-attachments/assets/4a9da351-66be-468f-958e-d3b37eecf66b" />

PySpark(Python)
```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("NotebookWordCountPython").getOrCreate()
sc = spark.sparkContext

textFile = sc.textFile("Files/rawFiles/wikiOfSpark.txt")
wordCount = (
    textFile.flatMap(lambda line: line.split(" "))
    .filter(lambda word: word != "")
    .map(lambda word: (word, 1))
    .reduceByKey(lambda a, b: a + b)
    .map(lambda x: (x[1], x[0]))  # Swap to (count, word)
    .sortByKey(ascending=False)   # Sort by count descending
    .take(5)
)

print(wordCount)
```

result:
<img width="822" height="145" alt="image" src="https://github.com/user-attachments/assets/b84b44ec-e87c-4f00-a075-1323ce556a77" />

