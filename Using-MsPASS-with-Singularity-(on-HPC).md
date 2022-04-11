# Introduction to Singularity
## What’s Singularity
Singularity is a container implementation that runs on HPC cluster environments. Singularity provides similar features as Docker, and can handle the “escalated privilege” issue of Docker. Singularity is compatible with Docker containers, which means that one can develop the container in Docker, and use Singularity as the runtime on HPC clusters. 

## Getting Started with Singularity
In this section, we will walk through the steps of building a singularity container. Unless otherwise noted, the following commands and outputs are run on the [stampede](https://www.tacc.utexas.edu/systems/stampede2) cluster of TACC. 

### Building A Singularity Image from Docker
Singularity is compatible with docker container, which is a more widely-used implementation. So we would recommend building a singularity image from docker.

First of all, use the following command to load the singularity module on HPC system:

```
module load tacc-singularity
```

Then, execute:

```
singularity build mspass.simg docker://wangyinz/mspass
```

The command above will build a Singularity container corresponding to the latest released MsPass docker container, and save to mspass.simg in the current directory.

For development purposes, one may want to build an image from a customized docker image. If your HPC environment supports docker runtime, you can follow these instructions to build a customized singularity image:

```
docker build -t local/mspass_dev .	# Build the docker image from Dockerfile

singularity build mspass.simg docker-daemon://local/mspass_dev
```

However, if the HPC environment doesn’t support docker (like TACC), one can first build the docker image on a local machine, and pack it into a tar file using:

```
docker save -o mspass_dev.tar local/mspass_dev		# Dump the docker image to a tar file on local machine
```

Then, transport this tar file to an HPC machine using scp or other protocols. To build the singularity image from a docker tar file, use:

```
singularity build mspass_dev.simg docker-archive://mspass_dev.tar
```

### Sandbox Mode
The approach described above produces images in Singularity Image File (SIF) format. SIF images are read-only and suitable for production. However, you might want to make changes on the image frequently. In such a case, you can add --sandbox option to build command to create a writable directory for interactive development. For example:

```
singularity build --sandbox mspass_dev.simg docker-archive://mspass_dev.tar
```

### Running a singularity container
After the image is created, launch the container with:

```
singularity run mspass_dev.simg
```

Similar to Docker, the Singularity executes the ENTRYPOINT script in the container when initiated by the run command. In the mspass image, the entrypoint script is stored in usr/sbin/start-mspass.sh. You can refer to the code [here](https://github.com/mspass-team/mspass/blob/master/scripts/start-mspass.sh). The application run in the container is determined by the environment variables passed to it. Without specifying, the container will run all facilities (scheduler, worker, db) in it, as a standalone node. For instructions on setting up roles for containers, please refer to the following sections.


# Running MsPass with Singularity
MsPass consists of 3 components: Mongodb server, Workers and Scheduler. In this section, we will first introduce how to configure and run these applications (MongoDB, Dask/Spark) with Singularity, then give the example script to automatically setup all nodes and applications.

## Manual Setup
In this part, we introduce how to manually run each application with Singularity.

### Running MongoDB with Singularity

** MongoDB Single Node Server **

Before starting a MongoDB server, please make sure you have a dedicated directory created for the database files. Here we assume that to be ./data. The command to start the mongoDB server for localhost only is:
```
singularity exec mspass.simg mongod --dbpath ./data --logpath ./log --fork --bind_ip_all
```
The --dbpath and --logpath options of mongod specify where to keep the database files and logs.
The --fork will let the MongoDB server process run in the background.
The --bind_ip_all will let the MongoDB instance bind to all ipv4 addresses of the machine.

Then, launch the client locally with:
```
singularity exec mspass.simg mongo
```
 
To stop the MongoDB server, type the following command in the mongo shell:
```
use admin
db.shutdownServer()
```

** MongoDB Shared Cluster Server **

Sharding is a method for distributing data across multiple nodes. MsPass supports sharding for mongodb server to improve the performance. A sharding mongodb cluster consists of 3 components: query router, config server and shards. For more information, please refer to (MongoDB Sharding)[https://www.mongodb.com/docs/manual/sharding/#:~:text=Sharding%20is%20a%20method%20for,capacity%20of%20a%20single%20server.].

Normally, we build the config server and query router on the same machine (master node). Assume we want to run the config server and query router on node-0, and shards on other nodes (node-1, node-2, … node-n):

First launch the config server and query router on node-0 using:
```
singularity exec mspass.simg bash -c 'mongod --port 27018 --configsvr --replSet configserver --dbpath ./data_config --logpath ./log_config --bind_ip_all &;
mongo --port 27018 --eval "rs.initiate({_id: \"configserver\", configsvr: true, version: 1, members: [{ _id: 0, host : \"node-0:27018\" }]})"; mongos --port 27017 --configdb configserver/node-0:27018 --logpath log_router --bind_ip_all &'
```

Then, add shard clusters to the mongodb collection on the master node:
```
singularity exec mspass.simg mongo --host node-1 --port 27017 --eval "sh.addShard(\"node-1\")"
singularity exec mspass.simg mongo --host node-2 --port 27017 --eval "sh.addShard(\"node-2\")"
…
singularity exec mspass.simg mongo --host node-n --port 27017 --eval "sh.addShard(\"node-n\")"
```

To launch shard nodes, login to each shard node (e.g. node-1) and use:
```
singularity exec mspass.simg mongod --port 27017 --shardsvr --replSet "rs1" --dbpath ./data_shard --logpath ./log_shard --bind_ip_all
singularity exec mspass.simg mongo --port 27017 --eval "rs.initiate({_id: \"rs1}\", version: 1, members: [{ _id: 0, host : \"node-1:27017\" }]})"
```

These commands initialize the shard replica set on the node, and configure the shard server. Please note that the “rs1” parts should be replaced with the correct index corresponding to the node number (node-2 -> rs2).

After the sharded cluster is deployed, one can shard the target collections by executing the following commands on the master node:
``` 
singularity exec mspass.simg mongo --host node-0 --port 27017 --eval "sh.shardCollection(\"DATABASE.COLLECTION}\", { INDEX: \"hashed\"})"
```

The example above shards the DATABASE.COLLECTION with a hashed shared key on the INDEX field. For more detailed information and instructions on sharding a collection, please refer to the manual (here)[https://www.mongodb.com/docs/manual/reference/method/sh.shardCollection/].
 

### Running Dask with Singularity

** Starting a Dask Scheduler **

To start a dask scheduler on node-0, use:
```
singularity exec mspass.simg dask-scheduler --port 8786
```
You might want to collect the log output of dask-scheduler by adding 
`> ./dask_scheduler_log 2>&1 & ` at the end of the command.

** Starting a Dask Worker Node ** 

Before starting a dask worker node, make sure you have created a directory to store the runtime data for dask. Here we assume that to be ./dask_worker_dir. The command to start a worker node is:
```
singularity exec mspass.simg dask-worker --nprocs 8 --nthreads 1 --memory-limit 0 --local-directory ./dask_worker_dir tcp://node-0:8786
```

It will start a worker node, and connect to the scheduler (node-0). And it configures the worker node to use 8 cores with 1 thread each. To learn more about settings for workers, please refer to the manual (here)[https://distributed.dask.org/en/stable/worker.html].

### Running Spark with Singularity

To start a spark scheduler on node-9, you will need to first specify environment variables $SPARK_HOME to the install directory of spark. To launch a spark scheduler, use:
```
singularity exec mspass.simg $SPARK_HOME/sbin/start-master.sh
```

To launch a spark worker, use 
```
singularity exec mspass.simg $SPARK_HOME/sbin/start-slave.sh spark://node-0:$SPARK_MASTER_PORT
```

To integrate MongoDB and Spark, first access the MongoDB in the same way as described above. Then to launch python shell with pyspark, use:
```
singularity exec mspass.simg pyspark \
--conf "spark.mongodb.input.uri=mongodb://node-0:$27017/test.misc" \
--conf "spark.mongodb.output.uri=mongodb://node-0:27017/test.misc" \
--conf "spark.master=spark://node-0:7077" \
--packages org.mongodb.spark:mongo-spark-connector_2.12:3.0.0
```

### Getting MongoDB, Dask/Spark Running Using Entrypoint
In addition to using the Singularity exec command to launch and configure each component, MsPass container supports another simple approach: Entrypoint.

The entrypoint script contains all the commands for setting up and starting MongoDB and Dask/Spark. Users only need to configure some variables before running the script. However, for users who want to customize the configuration for each component, they can still launch all components in the approach described in the last section.

In the entrypoint script, different roles are defined: db, dbmanager, shard, scheduler, worker and frontend. Each role corresponds to some components, specifying the role and running the script will launch the corresponding components.

Here is the definition of each role:
```
db: A standalone MongoDB server
dbmanager: A MongoDB master node running a query router and a config server, only necessary for a distributed shard cluster
shard: A MongoDB shard node running a shard replica, only necessary for a distributed shard cluster
scheduler: A scheduler node for Dask/Spark, users need to specify $MSPASS_SCHEDULER before running to determine whether dask or spark will be in use
worker: A worker node for Dask/Spark, users need to specify $MSPASS_SCHEDULER before running
frontend: A jupyter notebook instance, usually runned in the same machine as db/dbmanager
all: Default value, it starts MsPass system on a standalone machine, running a MongoDB server, a scheduler, a worker, and a jupyter frontend instance.
```

To launch one certain role for MsPass, first set the SINGULARITYENV_MSPASS_ROLE environment variable, then start the singularity instance using singularity run command.
For example, to start a standalone instance, use:
```
SINGULARITYENV_MSPASS_ROLE=all;
singularity run mspass.simg
```

For more information on the usage of entrypoint script, please refer to the source code (here)[https://github.com/mspass-team/mspass/blob/master/scripts/start-mspass.sh]. Some other important environment variables are listed below:
```
SINGULARITYENV_MSPASS_WORK_DIR: The directory that stores worker’s runtime data
SINGULARITYENV_MSPASS_SCHEDULER_ADDRESS: The IP Address of the scheduler node
SINGULARITYENV_MSPASS_DB_PATH: The directory that stores mongodb data, should be either ‘tmp’ or ‘scratch’ on the TACC machine
SINGULARITYENV_MSPASS_DB_ADDRESS: The IP Address of the mongodb server
```

More example can be found in (distributed_node)[https://github.com/mspass-team/mspass/blob/master/scripts/tacc_examples/distributed_node.sh] and (single_node)[https://github.com/mspass-team/mspass/blob/master/scripts/tacc_examples/single_node.sh].
