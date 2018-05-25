
# ska2grid quick start

## Index

* [Introduction](#intro) <br>
* [Grid Storage](#storage) <br>
* [JDL requirements](#jdl) <br>
* [Downtime notifications](#downtime) <br>

## <a name="intro"></a>Introduction

The `skatelescope.eu` VO has been configured on the following SURFsara Grid systems:

- dCache storage: `srm.grid.sara.nl`
- Gina cluster: `gina.sara.nl` 
- CVMFS - the following repositories are mounted on the Gina cluster worker nodes:
  - Ska software: `/cvmfs/skatelescope.eu/`
  - Lofar software: `/cvmfs/softdrive.nl/lofar_sw/`
- grid_UI: for proxy creation with `voms-proxy-init --voms skatelescope.eu`

The WMS has not been configured to support the VO as the jobs will be submitted via the Dirac GridPP system.

## <a name="storage"></a>Grid Storage

The backend of Grid storage at SURFsara is `dcache`. The storage element located at SURFsara is accessible from any Grid cluster or UI for storing and retrieving large amounts of data. It consists of magnetic tape storage and hard disk storage and both are addressed by a common file system. You can access the Grid storage with Grid storage clients, through interfaces that speak protocols like SRM, GridFTP, GSIdCap or Webdav.

The `skatelescope.eu` VO allocation has `disk-only` allocation (no tape). The total is 200TB equally spread over four skatelescope.eu_writediskpools of 50TB each. The storage can be accessed via the SRM and GridFTP interfaces.

You can refer to your files on the Grid with two different ways depending on which storage client you use to manage your files:

* Transport URL or TURL:

```sh
gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/
```

* Storage URL or SURL:

```sh
srm://srm.grid.sara.nl/pnfs/grid.sara.nl/data/skatelescope.eu/disk/
```

Some examples with typical grid clients, such as `uberftp/globus/gfal`:

* List directories:

```sh
uberftp -ls gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/
```

* Make a directory:

```sh
uberftp -mkdir gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/natalie_test/
```

* Remove a file or directory:

```sh
uberftp -rm gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/natalie_test/testfile
uberftp -rm -r gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/natalie_test/
```

* Transfer files:

```sh
globus-url-copy -v file:///`pwd`/testfile gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/natalie_test/testfile # transfer a local file to the Grid Storage 
```

```sh
globus-url-copy -vb gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/natalie_test/testfile file:///`pwd`/test_natalie # transfer file from Grid Storage to UI or worker node
```

* Rename a file

```sh
# gfal storage client allows remote rename
gfal-rename gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/natalie_test/oldfilename gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/natalie_test/newfilename
```

## <a name="jdl"></a>JDL requirements

The `skatelescope.eu` VO has been configured on the Gina compute cluster. The information is published on the BDII, see:

```sh
lcg-infosites --vo skatelescope.eu ce | grep sara
   7104	    166	      2194	   1857	    337	creamce.gina.sara.nl:8443/cream-pbs-medium
   7104	    168	      2195	   1859	    336	creamce2.gina.sara.nl:8443/cream-pbs-medium
   7104	    172	      2195	   1859	    336	creamce3.gina.sara.nl:8443/cream-pbs-medium
```   

At the moment of writing only the medium queue is configured, but you can submit to all non system queues through the `creamce` or simply ask us to add other queues to your VO (e.g. short or long). The maximum walltime for jobs submitted to the medium queue is 36 hours.

* The CE domains in case you use the parameter "other.GlueCEInfoHostName" are:

```sh
creamce.gina.sara.nl
creamce2.gina.sara.nl
creamce3.gina.sara.nl
```

* If you specify "other.GlueCEUniqueID", the values can be:

```sh
creamce2.gina.sara.nl:8443/cream-pbs-medium
creamce3.gina.sara.nl:8443/cream-pbs-medium
creamce.gina.sara.nl:8443/cream-pbs-medium
```

* You can schedule the jobs on the Gina cluster without specifying the queue by adding the following line in the `.jdl`:

```sh
Requirements=(RegExp("gina", other.GlueCEUniqueID));
```

* To request high memory nodes you can request more cores, just counting on 8GB per requested core. There is no need to specify the CE requirements (GlueHostMainMemoryRAMSize) because it does not take any effect on the Gina cluster. For example, to request 32 GB of memory on Gina you need to specify 4 cores per job on the same node by adding the following lines  in the `.jdl`:

```sh
SmpGranularity = 4;
CPUNumber = 4;
```

#### Simple creamce test

Here is an example of direct job submission to the creamce with the `glite-` tools:

* Inspect the example files [here](https://github.com/sara-nl/ska2grid/tree/master/ska_test). The `wrapper.sh` is a simple test that:

    - checks the host info once the job lands on a worker node
    - sends an email to the user that the job has successfully started
    - transfers a few files from the dedicated Grid storage allocation to the worker node
    - transfers a file from the worker node back to the Grid storage
    - lists all final files and exits

* Submit the job directly to the creamce:

```sh
glite-ce-job-submit -d -a -r creamce.gina.sara.nl:8443/cream-pbs-medium simple.jdl
#https://creamce.gina.sara.nl:8443/CREAM867918616
```

* Check the job status:

```sh
glite-ce-job-status https://creamce.gina.sara.nl:8443/CREAM867918616
#******  JobID=[https://creamce.gina.sara.nl:8443/CREAM867918616]
#	Status        = [IDLE]

glite-ce-job-status https://creamce.gina.sara.nl:8443/CREAM867918616
#******  JobID=[https://creamce.gina.sara.nl:8443/CREAM867918616]
#	Status        = [REALLY-RUNNING]

$ glite-ce-job-status https://creamce.gina.sara.nl:8443/CREAM867918616
#******  JobID=[https://creamce.gina.sara.nl:8443/CREAM867918616]
#	Status        = [DONE-OK]
#	ExitCode      = [0]
```

* Retrieve the job output:

```sh
glite-ce-job-output https://creamce.gina.sara.nl:8443/CREAM867918616
#2018-05-11 14:43:24,091 INFO - For JobID [https://creamce.gina.sara.nl:8443/CREAM867918616] output will be stored in the dir ./creamce.gina.sara.nl_8443_CREAM867918616
```

* More logging info:

```sh
glite-ce-job-status -L 2 https://creamce.gina.sara.nl:8443/CREAM867918616
```

## <a name="downtime"></a>Downtime notifications

* Ongoing maintenance

You can lookup announcements for the current status of the Grid systems on the [SURFsara website](https://userinfo.surfsara.nl/) user info by browsing to:

    Systems > System status > Grid: National e-Infrastructure Grid Maintenances

Or go directly to the [Grid Downtimes link](http://web.grid.sara.nl/cgi-bin/eInfra.py).

* Upcoming maintenance

If you use want to receive notifications for upcoming downtimes and maintenances, you can create personal subscriptions to receive announcements tailored specifically for the Grid services and clusters. Create a subscription in this link (from a browser that your Grid certificate is installed): https://operations-portal.egi.eu/downtimes/subscription by using the following rule:

Rule | Region | Site | Node | Service | VO
--- | --- | --- | --- | --- | --- 	
I WANT | NGI_NL | ALL | ALL | ALL | ALL