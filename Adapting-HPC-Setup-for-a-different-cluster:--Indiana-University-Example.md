# Adapting HPC Setup - Gary L. Pavlis
## What is this document and how is it structured
I wrote this wiki page as an example of how to set up a local cluster environment using the templates and documentation here on github. The example is for the HPC systems at Indiana University (IU).  IU has multiple research clusters.  I'm going to use the one available at the time of this writing (early 2023) they call *carbonate*.   It is a general purpose cluster for HPC computing for IU faculty and students and has an architecture that will work with our standard docker container.  A special feature it will allow me to exploit is the system they call the "REsearch Desktop" (RED).   RED provides a graphical interface to a set of head notes that will be extremely useful using jupyter as our front end.   I will need to do some special work then to allow me to run the notebook through the head node.  I want to try to have the notebook server running by itself on the head node and have all the computational work done on compute notes.  

The rest of this document is more or less a log of what I needed to do to get mspass running in this environment.   I plan to faithfully record my successes and failures.  That may make it harder to read but it should give anyone looking at this a better perspective on what they might face. 

## Blog of Pavlis Efforts
### Step 1:  Set up singularity
An existing entry on the wiki for MsPASS (follow [this link](https://github.com/mspass-team/mspass/wiki/Using-MsPASS-with-Singularity-(on-HPC)) describes how to set up singularity.  IU uses singularity and the same software management system as TACC.  Here is a log of the commands I issued to the head node on RED in a "terminal" window:   
```
module load singularity   # minor different from tacc version that adds a tacc tag
singularity build mspass.simg docker://wangyinz/mspass
```
The wiki page referenced above has a bunch of extra stuff that I think is just extraneous for my use.   The singularity build line seems to work fine and I'll see if I can just run the file it creates called mspass.simg

I just tried to see what happens running this with this line:
```
singularity run mspass.simg
```
As I kind of expected that failed with this message:
```
[WARN  tini (21508)] Tini is not running as PID 1 and isn't registered as a child subreaper.
Zombie processes will not be re-parented to Tini, so zombie reaping won't work.
To fix the problem, use the -s option or set the environment variable TINI_SUBREAPER to register Tini as a child subreaper, or run Tini as PID 1.
mkdir: cannot create directory '/logs': Read-only file system
/usr/sbin/start-mspass.sh: line 279: /logs/dask-scheduler_log_9hBOqd3YAb8k: No such file or directory
/usr/sbin/start-mspass.sh: line 280: /logs/dask-worker_log_9hBOqd3YAb8k: No such file or directory
mkdir: cannot create directory '/db': Read-only file system
2023-01-06T09:23:44.863-0500 F  CONTROL  [main] Failed global initialization: FileNotOpen: Failed to open "/logs/mongo_log"
[I 09:23:46.530 NotebookApp] Writing notebook server cookie secret to /N/home/u070/pavlis/Carbonate/.local/share/jupyter/runtime/notebook_cookie_secret
[I 09:23:47.301 NotebookApp] Serving notebooks from local directory: /N/home/u070/pavlis/Carbonate
[I 09:23:47.301 NotebookApp] Jupyter Notebook 6.2.0 is running at:
 ** Juypter actually launched here but would be useless give above ***
```
The messages show a clear problem with paths.  I retrospect I expected that would be a problem but I was taking the hacker approach to just go for it to see what happened.  

What I need to do is create a startup job script using the templates on github.   That is a very different thing so I'm going to start a new section on the topic. 

### Modifying job scripts
The first thing I had to do was revisit the mspass documentation page that is the primary reference really for this problem.  I wrote it so I can read it easily.   A warning to future readers is that page will likely be changed after I finish going through the process described in this blog.  The reference here is the page in the MsPASS documentation with the (current - it could change) title [MsPASS In-Depth Overview](https://www.mspass.org/getting_started/getting_started_overview.html).

What that made me realize is that the wiki page on singularity led me down the wrong path.  Having written that document I should have remembered that, but this is an example of a mistake worth preserving.  Don't do what I just did other than building the container with singularity build.

That said, I downloaded a startup shell script template from github to use as a template.  I wanted to get mspass working with multiple nodes on the IU system so I chose not the example listed in the documentation but the one called `scripts/tacc_examples/distributed_node.sh`.

Worked on that a bit and realized I should get the single node version running first.  There are complexities in the distributed node job with ssh communication between nodes that are going to be more challenging.  

  