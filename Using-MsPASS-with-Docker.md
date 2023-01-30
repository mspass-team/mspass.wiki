# Purpose of this wiki page
This wiki page is intended to be used as a quick reference for running docker on a desktop system.
It assume you have read the section of the documentation on this topic found [here](https://www.mspass.org/getting_started/run_mspass_with_docker.html).  

# Setting up docker
There are good online instructions for installing docker on docker's web site.   Follow one of the following links base on the operating system your desktop is running:   
[Windows](https://docs.docker.com/desktop/install/windows-install/),
[MacOS](https://docs.docker.com/desktop/install/mac-install/), and
[Linux](https://docs.docker.com/desktop/install/windows-install/).

You will need admin (root) privileges on the machine to install docker.

On Macs Docker is a normal package available for download [here](https://www.docker.com/).   It is installed in the standard manner most Mac user's will be familiar with.   It is installed in the Applications folder.  To launch the docker daemon simply double click the application icon in the usual Mac way.   It will create an icon on the task bar that can be used to terminate the daemon and a few other tasks that are described in the documentation for the software.

For linux system docker would normally be installed through the package manager used by that flavor of unix.  For example, [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04) is a useful source for ubuntu.
There is one trick not in the standard install instruction you should be aware of.  By default Docker can only be run with a sudo command.  That means each "docker" call below would need to be change to "sudo docker".   You can do that, but it can get annoying.  To avoid this you need to manipulate groups to get your user name in the same group as docker.   There are variants in Unix about how groups are handled.  [Follow this link ](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04) for instructions on Ubuntu.   You also may find it necessary to restart your machine to get the revised groups to be recognized.

To proceed from here we assume Docker has been installed and the docker daemon is running in the background.
## Configuring the virtual machine
Once you have docker setup properly, use the following command in a terminal to pull the docker image from Docker Hub to your local machine:

    docker pull mspass/mspass

Alternatively, or in addition you may want to fetch the development container that has a set of standard debugging tools 
installed for use within the container:

    docker pull mspass/mspass_dev

Be patient as this can take a few minutes.  Note you can run this command from anywhere.  It loads data only in the virtual machine data space so you will not see anything happen in the directory where you run this command but it will eat of a few hundred megabytes on your disk. Any data created and stored inside the container will be opaque from the local system (outside) except for the ones in the directories that are mounted to the container.

# Running docker

## Standard use for desktop all-in-one configuration

To run mspass via docker we assume you have an version of a terminal window open with a unix shell.  Use the cd command to 
make the working directory for you data the current directory.  The most common way to launch docker is as follows:

    docker run -p 8888:8888 -p 8787:8787  --mount src=`pwd`,target=/home,type=bind mspass/mspass

## Using docker to run only a local instance of MongoDB

Now you need to make a decision about where you will be storing data on your local system.   Most data in mspass is managed by MongoDB.   Here we set up MongoDB to run within the container but write to a local directory. We will refer to that top level directory in the remainder of this document as `DBDIR`.  Recognize that even if you store the data in the docker container a log file (mongo.log) will be written to your local machine.   Unless there are problems you need to sort out later with MongoDB interactions that log file is junk data that may need cleanup.   

To start MongoDB `cd` to the `DBDIR` you have chosen, and use this command to start the MongoDB server: 

    docker run --name MsPASS -d --mount src=`pwd`,target=/home,type=bind mspass/mspass

* The `--name` option will give the container under it will run the name `MsPASS`. 
* The `-d` option will let the container run as a daemon so that the process will be kept in the background. 
* The `--mount` option will bind current directory (`DBDIR`) on your system to _`/home`_ within the container.   _`/home`_ is the default directory for database files and logs. This option keeps the files outside of the container, so your data will be accessible after the container is removed. The container will create a _`data`_ directory for all the database files if _`/home/data`_ does not already exist.

Alternatively, if you are doing development or want to use MongoDB for another purpose you may want to be access MongoDB server from outside of the docker container.  If so, use the following command:

    docker run --name MsPASS -d -p 27017:27017 --mount src=`pwd`,target=/home,type=bind mspass/mspass

The only difference from the above is we add the  `-p 27017:27017` arguments to map host port 27017 to the container's port 27017. Note that 27017 is the default communications port for MongoDB. If there are collisions with port 27017 on the host change the first port number (e.g. to use port 9999 on the host use `-p 9999:27017`.)

The most common setup we is to run the mspass container with the jupyter notebook server running.  jupyter expects to communicate 
through port 8888 by default.  Similarly, if you are running dask it can be helpful to access the diagnostics page you can 
create easily creating an instance of the dask client.  This is a typical example:

    from mspasspy.client import Client
    mp_client = Client()
    db = mp_client.get_database('usarray2012')
    daskclient = mp_client.get_scheduler()

To allow access to the notebook's home page and the dask diagnostics page you can run docker like this:

    docker run --name MsPASS -d -p 8888:8888 -p 8787:8787 --mount src=`pwd`,target=/home,type=bind mspass/mspass

Noting you can map either 8888 or 8787 to a different port if there are local collisions in the manner noted above.
