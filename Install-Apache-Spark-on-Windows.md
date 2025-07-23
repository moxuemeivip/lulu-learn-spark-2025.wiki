# Install Java SDK
Start > type cmd> click Command Prompt.

`java -version`

If you don’t have Java installed:

* Downlaod jdk-xxx.exe from https://java.com/en/download/ and intall it on your windows machine.

> `Notes, I'm using spark spark-4.0.0-bin-hadoop3, with this version, Java 11 and 24 runing with class file runtime error like following:`

> `C:\Spark\spark-4.0.0-bin-hadoop3\bin\spark-shell`
> `Error: LinkageError occurred while loading main class org.apache.spark.launcher.Main`
>         `java.lang.UnsupportedClassVersionError: org/apache/spark/launcher/Main has been compiled by a more recent version of the Java Runtime (class file version 61.0), this version of the Java Runtime only recognizes class file versions up to 55.0`

> `So I re-installed my java SDK to 17, downoad from https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html`

* Add JAVA_HOME system environment variable with value for example C:\Program Files\Java\jdk-17.

Run command to check the java version:

<img width="643" height="177" alt="image" src="https://github.com/user-attachments/assets/b1a99328-6d74-4173-9641-31995674652a" />


# Install Python

<img width="742" height="791" alt="image" src="https://github.com/user-attachments/assets/95a7e727-2225-499a-881a-627a7b4c4f64" />

# Download Apache Spark

To downlaod the latest from https://spark.apache.org/downloads.html

# Extract Spark

<img width="698" height="392" alt="image" src="https://github.com/user-attachments/assets/3b10f1c1-7201-4b23-9957-fd129c9171b5" />

# Install Hadoop WinUtils

<img width="723" height="309" alt="image" src="https://github.com/user-attachments/assets/0f9fe6d4-aebd-46c3-b239-9ece9f8739a4" />


# Set SPARK_HOME
Variable Name type SPARK_HOME, Variable Value type C:\Spark\spark-4.0.0-bin-hadoop3.

# Set Hadoop_HOME
variable name type HADOOP_HOME, Variable Value type C:\Hadoop.

# Update PATH
add two new path with %SPARK_HOME%\bin and %HADOOP_HOME%\bin

<img width="963" height="575" alt="image" src="https://github.com/user-attachments/assets/4ede9753-1a7f-427a-8463-ead17156223e" />

<img width="769" height="178" alt="image" src="https://github.com/user-attachments/assets/c087ea77-0546-41f9-9726-ee764dca4f10" />

# Launch Spark

## run Spark using spark shell

Run command prompt as administrator

`C:\Spark\spark-4.0.0-bin-hadoop3\bin\spark-shell`

<img width="951" height="431" alt="image" src="https://github.com/user-attachments/assets/f0ba4a60-3148-427b-81af-fd2e129e44c9" />


access by http://localhost:4040/

<img width="554" height="255" alt="image" src="https://github.com/user-attachments/assets/6ae7442f-9c71-43d9-a005-6213861c67c7" />

<img width="1408" height="754" alt="image" src="https://github.com/user-attachments/assets/cfee74e3-beaa-41a9-91ba-1231f20fb633" />

To exit Spark and close the Scala shell, press **ctrl-d** in the command-prompt

## run Spark using Python 

`C:\Spark\spark-4.0.0-bin-hadoop3\bin\pyspark`

<img width="1144" height="421" alt="image" src="https://github.com/user-attachments/assets/23670177-4842-4520-a966-346bae288a67" />

useful reference:
https://www.linkedin.com/pulse/install-apachespark-windows-nehal-bhagat-nbssc#:~:text=From%20a%20command%20line%2C%20enter,4.








