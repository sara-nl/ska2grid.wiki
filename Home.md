
# ska2grid quick start

## Index

* [Introduction](#intro) <br>
* [Grid Storage](#storage) <br>
* [JDL requirements](#jdl) <br>
* [Downtime notifications](#downtime) <br>

## <a name="intro"></a>Introduction

The 'skatelescope.eu' VO has been configured on the following SURFsara Grid systems:

- dCache storage
- Gina cluster
- CVMFS

The WMS has not been configured to support the VO as the jobs will be submitted via the Dirac GridPP system.

## <a name="storage"></a>Grid Storage

The backend of Grid storage at SURFsara is `dcache`. The storage element located at SURFsara is accessible from any Grid cluster or UI for storing and retrieving large amounts of data. It consists of magnetic tape storage and hard disk storage and both are addressed by a common file system.

The `skatelescope.eu` VO allocation has `disk-only` allocation (no tape). The total is 200TB equally spread over four skatelescope.eu_writediskpools of 50TB each.

You can refer to your files on the Grid with two different ways depending on which storage client you use to manage your files:

* Transport URL or TURL:

```sh
gsiftp://gridftp.grid.sara.nl:2811/pnfs/grid.sara.nl/data/skatelescope.eu/disk/
```

* Storage URL or SURL:

```sh
srm://srm.grid.sara.nl/pnfs/grid.sara.nl/data/skatelescope.eu/disk/
```

Some examples with typical grid clients:

* Listing directories:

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
