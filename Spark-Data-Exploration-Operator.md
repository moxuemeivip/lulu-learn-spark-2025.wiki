DataFrame 的探索类算子的作用，在于帮助开发者初步了解并认识数据，比如数据的模式（Schema）、数据的分布、数据的“模样”。  
<img width="551" height="217" alt="image" src="https://github.com/user-attachments/assets/24d533b3-f3a8-4fc9-925f-aad787c2d23d" /><br>
```python
from pyspark.sql import SparkSession

# Create SparkSession
spark = SparkSession.builder.appName("ExplorationOperator").getOrCreate()

# Create DataFrame
employees = [(1, "John", 26, "Male"), (2, "Lily", 28, "Female"), (3, "Raymond", 30, "Male")]
employeesDF = spark.createDataFrame(employees, ["id", "name", "age", "gender"])

# Print schema
employeesDF.printSchema()

# Show DataFrame content
employeesDF.show()

employeesDF.explain()
```
printSchema executed with expected result but show() failed with exception.  
```
`c:\GeekLearning\SparkBasic\DataTransformBasic\ExplorationOperator.py#L4-4` $ & C:/luluWorkspace/anaconda3/envs/spark_env/python.exe c:/GeekLearning/SparkBasic/DataTransformBasic/ExplorationOperator.py
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
26/02/06 13:28:27 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
root
 |-- id: long (nullable = true)
 |-- name: string (nullable = true)
 |-- age: long (nullable = true)
 |-- gender: string (nullable = true)

Exception ignored in: <_io.BufferedRWPair object at 0x000001A5B7758E40>+ 1) / 1]
Traceback (most recent call last):
  File "C:\luluWorkspace\anaconda3\Lib\socket.py", line 737, in write
OSError: [WinError 10038] An operation was attempted on something that is not a socket
26/02/06 13:28:32 ERROR Executor: Exception in task 0.0 in stage 0.0 (TID 0)
java.net.SocketException: Connection reset
        at java.base/sun.nio.ch.NioSocketImpl.implRead(NioSocketImpl.java:328)
        at java.base/sun.nio.ch.NioSocketImpl.read(NioSocketImpl.java:355)
        at java.base/sun.nio.ch.NioSocketImpl$1.read(NioSocketImpl.java:808)
        at java.base/java.net.Socket$SocketInputStream.read(Socket.java:966)
        at java.base/java.io.BufferedInputStream.fill(BufferedInputStream.java:244)
        at java.base/java.io.BufferedInputStream.read(BufferedInputStream.java:263)
        at java.base/java.io.DataInputStream.readInt(DataInputStream.java:393)
        at org.apache.spark.api.python.PythonRunner$$anon$3.read(PythonRunner.scala:774)
        at org.apache.spark.api.python.PythonRunner$$anon$3.read(PythonRunner.scala:766)
        at org.apache.spark.api.python.BasePythonRunner$ReaderIterator.hasNext(PythonRunner.scala:525)
        at org.apache.spark.InterruptibleIterator.hasNext(InterruptibleIterator.scala:37)
        at scala.collection.Iterator$$anon$11.hasNext(Iterator.scala:491)
        at scala.collection.Iterator$$anon$10.hasNext(Iterator.scala:460)
        at scala.collection.Iterator$$anon$10.hasNext(Iterator.scala:460)
        at org.apache.spark.sql.catalyst.expressions.GeneratedClass$GeneratedIteratorForCodegenStage1.processNext(Unknown Source)
        at org.apache.spark.sql.execution.BufferedRowIterator.hasNext(BufferedRowIterator.java:43)
        at org.apache.spark.sql.execution.WholeStageCodegenEvaluatorFactory$WholeStageCodegenPartitionEvaluator$$anon$1.hasNext(WholeStageCodegenEvaluatorFactory.scala:43)
        at org.apache.spark.sql.execution.SparkPlan.$anonfun$getByteArrayRdd$1(SparkPlan.scala:388)
        at org.apache.spark.rdd.RDD.$anonfun$mapPartitionsInternal$2(RDD.scala:893)
        at org.apache.spark.rdd.RDD.$anonfun$mapPartitionsInternal$2$adapted(RDD.scala:893)
        at org.apache.spark.rdd.MapPartitionsRDD.compute(MapPartitionsRDD.scala:52)
        at org.apache.spark.rdd.RDD.computeOrReadCheckpoint(RDD.scala:367)
        at org.apache.spark.rdd.RDD.iterator(RDD.scala:331)
        at org.apache.spark.scheduler.ResultTask.runTask(ResultTask.scala:93)
        at org.apache.spark.TaskContext.runTaskWithListeners(TaskContext.scala:166)
        at org.apache.spark.scheduler.Task.run(Task.scala:141)
        at org.apache.spark.executor.Executor$TaskRunner.$anonfun$run$4(Executor.scala:621)
        at org.apache.spark.util.SparkErrorUtils.tryWithSafeFinally(SparkErrorUtils.scala:64)
        at org.apache.spark.util.SparkErrorUtils.tryWithSafeFinally$(SparkErrorUtils.scala:61)
        at org.apache.spark.util.Utils$.tryWithSafeFinally(Utils.scala:94)
        at org.apache.spark.executor.Executor$TaskRunner.run(Executor.scala:624)
        at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
        at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
        at java.base/java.lang.Thread.run(Thread.java:842)
26/02/06 13:28:32 WARN TaskSetManager: Lost task 0.0 in stage 0.0 (TID 0) (Lulu2025.lan executor driver): java.net.SocketException: Connection reset
        at java.base/sun.nio.ch.NioSocketImpl.implRead(NioSocketImpl.java:328)
        at java.base/sun.nio.ch.NioSocketImpl.read(NioSocketImpl.java:355)
        at java.base/sun.nio.ch.NioSocketImpl$1.read(NioSocketImpl.java:808)
        at java.base/java.net.Socket$SocketInputStream.read(Socket.java:966)
        at java.base/java.io.BufferedInputStream.fill(BufferedInputStream.java:244)
        at java.base/java.io.BufferedInputStream.read(BufferedInputStream.java:263)
        at java.base/java.io.DataInputStream.readInt(DataInputStream.java:393)
        at org.apache.spark.api.python.PythonRunner$$anon$3.read(PythonRunner.scala:774)
        at org.apache.spark.api.python.PythonRunner$$anon$3.read(PythonRunner.scala:766)
        at org.apache.spark.api.python.BasePythonRunner$ReaderIterator.hasNext(PythonRunner.scala:525)
        at org.apache.spark.InterruptibleIterator.hasNext(InterruptibleIterator.scala:37)
        at scala.collection.Iterator$$anon$11.hasNext(Iterator.scala:491)
        at scala.collection.Iterator$$anon$10.hasNext(Iterator.scala:460)
        at scala.collection.Iterator$$anon$10.hasNext(Iterator.scala:460)
        at org.apache.spark.sql.catalyst.expressions.GeneratedClass$GeneratedIteratorForCodegenStage1.processNext(Unknown Source)
        at org.apache.spark.sql.execution.BufferedRowIterator.hasNext(BufferedRowIterator.java:43)
        at org.apache.spark.sql.execution.WholeStageCodegenEvaluatorFactory$WholeStageCodegenPartitionEvaluator$$anon$1.hasNext(WholeStageCodegenEvaluatorFactory.scala:43)
        at org.apache.spark.sql.execution.SparkPlan.$anonfun$getByteArrayRdd$1(SparkPlan.scala:388)
        at org.apache.spark.rdd.RDD.$anonfun$mapPartitionsInternal$2(RDD.scala:893)
        at org.apache.spark.rdd.RDD.$anonfun$mapPartitionsInternal$2$adapted(RDD.scala:893)
        at org.apache.spark.rdd.MapPartitionsR

```

Solution is to add following environment in the code:  
```python
import os
os.environ['PYSPARK_PYTHON'] = r'C:\luluWorkspace\anaconda3\envs\spark_env\python.exe'
```

To understand why encountering this issue, to break down the problem step by step:  

### **1. PySpark Architecture: Driver vs. Executors**
PySpark applications consist of two main components:
- **Driver**: The main Python process running your script (e.g., `ExplorationOperator.py`).
- **Executors**: Separate Python processes responsible for executing tasks (e.g., processing data).

These components communicate via **sockets** to coordinate work. For this communication to succeed, both the driver and executors must use **compatible Python environments** (i.e., the same Python interpreter with the same PySpark dependencies).


### **2. Why `os.environ['PYSPARK_PYTHON']` is Needed**
By default, Spark may not automatically use the same Python interpreter as your driver. For example:
- Your driver is running in the `spark_env` conda environment (where PySpark is installed).
- Without `PYSPARK_PYTHON`, Spark might default to the **system Python** (e.g., the base conda environment or Windows' system Python), which likely doesn’t have PySpark installed.

When executors launch with this mismatched Python environment, they fail to initialize properly (e.g., can’t import PySpark), causing the socket connection to the driver to be **reset** (hence the `SocketException`).


### **3. Why `printSchema()` Works Without It**
`employeesDF.printSchema()` is a **metadata operation** that runs **only on the driver**. It simply prints the schema of the DataFrame, which is stored in the driver’s memory. No executor tasks are needed, so no socket communication with executors occurs. Thus, it works regardless of the executor Python environment.


### **4. Why `show()` Fails Without It**
`employeesDF.show()` is an **action** that requires executors to process data. It triggers the following steps:
1. The driver sends tasks to executors to collect and display the DataFrame’s data.
2. Executors launch Python processes using the Python interpreter specified (or defaulted).
3. If the executor’s Python environment is mismatched (no PySpark), the process crashes.
4. The driver’s socket connection to the crashed executor is reset, leading to the `SocketException`.


### **5. Solution: Explicitly Set `PYSPARK_PYTHON`**
Adding `os.environ['PYSPARK_PYTHON'] = r'C:\luluWorkspace\anaconda3\envs\spark_env\python.exe'` tells Spark to use the **same Python interpreter** for executors as your driver (the one in the `spark_env` conda environment). This ensures compatibility and prevents the socket reset error.


### **Summary**
| Operation          | Requires Executors? | Works Without `PYSPARK_PYTHON`? |
|--------------------|---------------------|----------------------------------|
| `printSchema()`    | No (driver-only)    | Yes                              |
| `show()`           | Yes (executor tasks)| No (crashes due to env mismatch) |


Tried `employeesDF.show()` with and without the `PYSPARK_PYTHON` setting:  
- **Without the setting**: Executors use a mismatched Python, crash, and `show()` fails with the `SocketException`.  
- **With the setting**: Executors use the correct `spark_env` Python, and `show()` works.    
```
root
 |-- id: long (nullable = true)
 |-- name: string (nullable = true)
 |-- age: long (nullable = true)
 |-- gender: string (nullable = true)

+---+-------+---+------+
| id|   name|age|gender|
+---+-------+---+------+
|  1|   John| 26|  Male|
|  2|   Lily| 28|Female|
|  3|Raymond| 30|  Male|
+---+-------+---+------+

== Physical Plan ==
*(1) Scan ExistingRDD[id#0L,name#1,age#2L,gender#3]
```


I have base and spark_env conda environments and installed with different Python versions:  
(base):Python 3.13.5  
(spark_env):Python 3.9.25  

==>确保 Spark 使用的是你当前激活的 Conda 环境中的 Python，而不是系统默认的 Python。  


