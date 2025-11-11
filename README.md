# 🐘 Hadoop Cluster TP with Docker Compose

## 📘 Description
This project demonstrates how to build a **mini Hadoop cluster** using **Docker Compose**.  
It includes one **master node** and two **slave nodes**, running HDFS, YARN, and MapReduce.

The cluster is used to process a text file (`purchases.txt`) with the **WordCount** MapReduce job,  
to count how many times each word appears.

---

## 🏗️ Project Structure

D:\hadoop_project
│
├── docker_cluster
│ └── docker-compose.yml # Defines the Hadoop cluster (1 master + 2 slaves)
│
├── purchases.txt # Input file (uploaded to HDFS)
├── wordcount_result.txt # Output result (downloaded from HDFS)
└── README.md # Documentation file


---

## ⚙️ How to Run

### 1️⃣ Prerequisites
- Install **Docker** and **Docker Compose**
- Enable drive sharing for `D:` in Docker Desktop (Settings → Resources → File Sharing)

### 2️⃣ Start the cluster
Open PowerShell inside the folder that contains `docker-compose.yml`, then run:
```bash
docker compose up -d


Check containers:

docker ps


You should see:

hadoop-master
hadoop-slave1
hadoop-slave2

3️⃣ Access the master container
docker exec -it hadoop-master bash
./start-hadoop.sh

4️⃣ Upload input file to HDFS
hdfs dfs -mkdir -p /datasets/input
hdfs dfs -put /shared_volume/purchases.txt /datasets/input/

5️⃣ Run the WordCount job
hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar \
  wordcount /datasets/input /datasets/output_wc

6️⃣ View the result
hdfs dfs -cat /datasets/output_wc/part-r-00000 | head
hdfs dfs -get /datasets/output_wc/part-r-00000 /shared_volume/wordcount_result.txt

🌐 Hadoop Web UIs
Service	URL
HDFS (NameNode)	http://localhost:9870

YARN (ResourceManager)	http://localhost:8088

Job History	http://localhost:19888


👨‍💻 Author

GHALLAB ISMAIL
Big Data – TP1: Hadoop Cluster with Docker
SUPMTI