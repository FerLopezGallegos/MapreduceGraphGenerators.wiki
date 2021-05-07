The results were obtained from the execution carried out in Amazon EMR. This is a Spark and Hadoop managed service with which you can quickly create clusters and easily manage them.

EMR allows you to create clusters made up of different types of virtual machines. For this particular job, the test clusters were built using three different types of virtual machines: `m4.large`, `m4.xlarge`, `m4.2xlarge` (for more details see [Amazon EC2 Instance Types](https://aws.amazon.com/es/ec2/instance-types/)). The operating system for all machines is Amazon Linux release 2 (Karoo). The Hadoop version installed is 2.10.1 (emr-5.32.0).

The Table shows a summary of each configuration of the clusters where the tests are run.

| Cluster | Workers           | Tipo de instancia | vCore total  | RAM total (GB)| 
| ------- |:--------:| ---------:|:-------------:|:-------------:|
| C8-1    | 8        | m4.large  | 16 | 64    |
| C8-2    | 8        | m4.xlarge | 32 | 128   |
| C8-3    | 8        | m4.2xlarge| 64 | 256   |
| C16-1   | 16       | m4.large  | 32 | 128   |
| C16-2   | 16       | m4.xlarge | 64 | 256   |
| C16-3   | 16       | m4.2xlarge| 128| 512   |
| C32-1   | 32       | m4.large  | 64 | 256   |
| C32-2   | 32       | m4.xlarge | 128| 512   |
| C32-3   | 32       | m4.2xlarge| 256| 1024  |


The algorithms are implemented in the Java language, whose project is called D1 for directed graphs. U_3_3 for undirected graphs. The source code is at [GitHub](https://github.com/FerLopezGallegos/Hadoop-R3MAT). In addition, all projects provide a jar file that allows generating the graphs from the command line of the main node of the cluster by executing an instruction as follows:

### Directed Graph

Step by step to generate a **directed** graph of _n_ nodes.
1. Make sure to remove any _output_ from any previous run.

```
hadoop fs -rm -r /hrmat
```
2. Run the generator.
    * n: Number of nodes in the graph.
    * w: Number of worker nodes in the cluster.
```
hadoop jar h4dg.jar -n <n> -m <w>
```
### Undirected Graph

Step by step to generate a **undirected** graph of _n_ nodes.
1. Make sure to remove any _output_ from any previous run.

```
hadoop fs -rm -r /hrmat
```
2. Run the generator.
    * n: Number of nodes in the graph.
    * w: Number of worker nodes in the cluster.
```
hadoop jar h4ug.jar -n <n> -m <w>
```