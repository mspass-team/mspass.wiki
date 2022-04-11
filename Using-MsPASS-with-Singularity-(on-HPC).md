# Introduction to Singularity
## What’s Singularity
Singularity is a container implementation that runs on HPC cluster environments. Singularity provides similar features as Docker, and can handle the “escalated privilege” issue of Docker. Singularity is compatible with Docker containers, which means that one can develop the container in Docker, and use Singularity as the runtime on HPC clusters. 

## Getting Started with Singularity
In this section, we will walk through the steps of building a singularity container. Unless otherwise noted, the following commands and outputs are run on the [stampede](https://www.tacc.utexas.edu/systems/stampede2) cluster of TACC. 

### Building A Singularity Image from Docker
Singularity is compatible with docker container, which is a more widely-used implementation. So we would recommend building a singularity image from docker.

First of all, use the following command to load the singularity module on HPC system:

`module load tacc-singularity`

Then, execute:

`singularity build mspass.simg docker://wangyinz/mspass`

The command above will build a Singularity container corresponding to the latest released MsPass docker container, and save to mspass.simg in the current directory.

For development purposes, one may want to build an image from a customized docker image. If your HPC environment supports docker runtime, you can follow these instructions to build a customized singularity image:

```
docker build -t local/mspass_dev .	# Build the docker image from Dockerfile

singularity build mspass.simg docker-daemon://local/mspass_dev
```

However, if the HPC environment doesn’t support docker (like TACC), one can first build the docker image on a local machine, and pack it into a tar file using:

`docker save -o mspass_dev.tar local/mspass_dev		# Dump the docker image to a tar file on local machine`

Then, transport this tar file to an HPC machine using scp or other protocols. To build the singularity image from a docker tar file, use:

`singularity build mspass_dev.simg docker-archive://mspass_dev.tar`

### Sandbox Mode
The approach described above produces images in Singularity Image File (SIF) format. SIF images are read-only and suitable for production. However, you might want to make changes on the image frequently. In such a case, you can add --sandbox option to build command to create a writable directory for interactive development. For example:

`singularity build --sandbox mspass_dev.simg docker-archive://mspass_dev.tar`

### Running a singularity container
After the image is created, launch the container with:

```singularity run mspass_dev.simg```

Similar to Docker, the Singularity executes the ENTRYPOINT script in the container when initiated by the run command. In the mspass image, the entrypoint script is stored in usr/sbin/start-mspass.sh. You can refer to the code [here](https://github.com/mspass-team/mspass/blob/master/scripts/start-mspass.sh). The application run in the container is determined by the environment variables passed to it. Without specifying, the container will run all facilities (scheduler, worker, db) in it, as a standalone node. For instructions on setting up roles for containers, please refer to the following sections.

