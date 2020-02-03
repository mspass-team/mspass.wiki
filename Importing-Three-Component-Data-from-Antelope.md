# Importing Data from Antelope
## Prerequisites
This tutorial assumes you have access to the Antelope software.  Antelope is commercial software from Boulder Real Time Technologies [(BRTT)](http://brtt.com). Antelope is available to most U.S. universities at no cost as described [here](http://www.brtt.com/education_and_academic_research.html).  The tools described here are all part of the contrib library that is open source software compiled using Antelope libraries.   Building the contrib library is a step now automated in their install scripts, but this tutorial assumes contrib was built successfully.

The objective of this tutorial is to take a clean Antelope database and build a dataset in MsPASS of all waveforms matching a set of picks in an Antelope arrival table. An assumption in this tutorial is that you will run Antelope and MsPASS commands on the same machine or at least a pair of machines that have access to the same file systems.  If that is not the case, we leave the problem of moving the data files around to the reader.
## Antelope Processing Steps
This tutorial focuses on creating data bundled as three component (Seismogram) objects.   It uses the prototype C++ code that was the parent of the ccore library in mspasspy.  Although this procedure could be readily modified to use segmented data (e.g. web services downloads of event waveforms driven by event tables) it is known to work best with continuous data to avoid a persistent problem in Antelope in handling segmented data with overlapping waveform segments.  

The following are the minimal requirements for the Antelope database related to the dataset you aim to import to MsPASS:
1. All the data to be processed must be indexed (usually with miniseed2db) to yield a valid wfdisc table.
2. You will need a complete "dbmaster" that can be properly linked to every wfdisc tuple.  The minimum tables required are site and sitechan.  For large datasets you may need to work with the kludge solution Antelope uses for handling duplicate station and channel names with the tables snetsta and schanloc.  
3. The waveforms you will select will be driven by CSS3.0 catalog tables.  That is, the tables event, origin, assoc, and arrival.   The procedure aims to build a Seismogram object in a user defined time window around every row (tuple) in the arrival table you supply.  The catalog tables must be correctly constructed.  A good test to see what you will get is to run dbe on the working database and create the standard catalog view:  event->origin->assoc->arrival where the "->" symbol means a database (right) join.   Note event->origin join should also contain a subset with orid==prefor.   That view defines the upper limit on what you should get from the procedure below.

It would normally be a good idea to also run dbverify on your (Antelope) database to look for any serious problems.  Unfortunately, a long term issue with dbverify is it tends to produce a verbose log of errors that may not actually cause any problems so perhaps better advise is to run dbverify if you encounter problems.  

The next step is to run the contrib program _extract_events_.  Even if you used this program before it would be wise to read the man page for this program before proceeding.  You WILL need to edit the default parameter file.  The following need to be changed from the defaults:
1. save_as_3c_objects should be set true
2. You may want to adjust the time window paramters data_window_start, data_window_end, processing_window_start, and processing_window_end.   
3. You may not want the default resampling recipe.   extract_events aims to produce a uniform dataset with all the data resampled to a common sample rate.  See the man page for guidance on how to define that recipe.  
4.  You may need to change the default recipe with the tag StationChannelMap.  See the man page for extract_events for guidance.
5.  For this procedure change use_arrival_table to true.   By default extract_events will extract all waveform segments around all predicted arrivals.  

Compared to the preparation running extract_events is simple:
```
extract_events dbin dbout
```
where dbin is the name of your input and dbout is a (temporary) database you will use to index the segmented data.  The above command can take many hours to complete with large data sets.  For very large data sets (e.g. USArray) you will almost certainly need to run the above command multiple times due to the data volume.  

The final step requires processing through an intermediate stream format used by the [seispp](http://www.indiana.edu/~pavlab/software/seispp/index.html)package.  A basic command you can use for this purpose is the following:
```
db2seispp db | export_to_mspass 
```
were db should be the database name you as dbout for extract_events.  By default the export_to_mspass program writes two files called MsPASSexport.d3C and MsPASSexport.yaml.   The d3C file is a binary raw file of data sample data and the yaml file is the "header"/Metadata defined in a yaml format.  

the db2seispp program only loads a minimal set of attributes from the Antelope database.  To import additional data to MsPASS from the Antelope database you can use an additional tool called dbloadhdr that can be inserted in the above command.  i.e. replace the above with the following:
```
db2seispp db | dbloadhdr | export_to_mspass
```
You will likely want to alter the parameter files dbloadhdr.pf and export_to_mspass.pf for consistency.   Specifically, any attributes you tell dbloadhdr to load should appear in the list for export_to_mspass or they will be ignored.  
## Loading Data into MongoDB
The steps here assume you have MsPASS installed on your local machine.   If you are running MsPASS with the docker container you may need to copy the data files you created in the previous section to the container.   In either case, we assume you have a shell running on either the local host or the docker container.  You need to then run a variant of this sequence of commands:
```
cd wdir # change wdir to the directory where you placed the data files from export_to_mspass
python   # You may need python3 depending on your environment
```
At the python prompt enter the following:
```
from mspasspy.importer.seispp import dbsave_indexdata
dbsave_indexdata(filename,dbname)
```
where `filename` should  be replaced by the base name (i.e. without the .yaml and .d3C extension) of the data set to be loaded, and dbname is the database name you want to create in MongoDB.   For large datasets this command can take several minutes to complete with most of the time spent parsing the yaml file.  When finished you can check the output with a couple simple MongoDB commands.   In the same or a new python interpreter try the following:
```
from pymongo import MongoClient()
client=MongoClient()
db=client['mydbname']   # substitute the database name you defined here
wfcol=db.wf
print('wf collection size=',wfcol.estimated_data_count())
a=wfcol.find_one()
print('First document in wf collection')
print(a)
```
Experienced python programmers may want to substitute pretty print (import pprint) in the last line.
## Normalization (optional)
MsPASS defines two additional collections that are used for putting all the station and source coordinate information in a single place.  MsPASS has two functions that can be used to scan the wf collection, sort out unique positions, and build the collection of unique entries with a cross reference back to the wf collection.   To build these two useful collections run the following script in your python3 interpreter.  
```
from pymongo import MongoClient()
from mspasspy.importer.normalize import load_site_wf
from mspasspy.importer.normalize import load_source_wf
client=MongoClient()
db=client['dbname']  # again substitute your database name
load_site_wf(db)
load_source_wf(db)
```
Both the load functions will produce nothing by default.   You can get summary result on number of unique entries for each table by adding the argument `verbose=True` to each of the load commands.

