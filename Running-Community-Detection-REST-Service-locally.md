[java]: https://www.oracle.com/java/index.html
[docker]: https://www.docker.com/

Running Community Detection REST Service locally
==================================================

The following steps cover running the Community Detection REST Service locally.

**DISCLAIMER:** 

The instructions below should work on MacOS and Linux, but have not been tested on Windows. The instructions below used version `0.7.1` of the Community Detection REST Service. These instructions may contain errors and omissions. Please follow at your own risk.

### Step 1 Install required software

To run Community Detection REST Service locally the following software must
be installed: 

* [Java][java] 11+

* [Docker]

### Step 2 Create directories

Open a terminal and run the following commands to create `communitydetection`, 
needed subdirectories, and to set `communitydetection` as the current working directory.

```bash
# create directories communitydetection/logs and communitydetection/tasks
mkdir -p communitydetection/logs communitydetection/tasks
cd communitydetection
```

### Step 3 Download or build Community Detection REST Service Application

The Community Detection REST Service Application can be obtained in one of two ways:

 1. From [Releases link on this repository](https://github.com/cytoscape/communitydetection-rest-server/releases), download the the Community Detection REST Service Application jar file. The file is named in this format: `communitydetection-rest-<VERSION>-jar-with-dependencies.jar`
    to the `communitydetection` directory created in Step 1.

**OR**

 2. To build follow [these instructions](https://github.com/cytoscape/communitydetection-rest-server#building-community-detection-rest-service)
    and the jar file it will be located under the `target/` directory upon successful build

Copy the `communitydetection-rest-<VERSION>-jar-with-dependencies.jar` to the `communitydetection` directory.

### Step 3 Create main configuration file

This step creates a template configuration file used by the Community Detection REST Service. 
An example `communitydetection.conf` file can be found [here](https://github.com/cytoscape/communitydetection-rest-server/blob/master/systemdservice/communitydetection.conf)

```bash
# Generate template configuration file
java -jar communitydetection-rest-0.7.1-jar-with-dependencies.jar --mode exampleconf > communitydetection.conf
```

**NOTE:** Be sure to replace `/tmp` with absolute path (ie /home/foo/communitydetection) to `logs` and `tasks` in `communitydetection.conf` file

### Step 4 Obtain the algorithms configuration file

The algorithms configuration file denotes what algorithms 
are accessible by the Community Detection REST Service.

Download [this file](https://github.com/cytoscape/communitydetection-rest-server/blob/master/systemdservice/communitydetectionalgorithms.json)
saving it to the same directory where `communitydetection.conf` file resides. 
Be sure the file name remains `communitydetectionalgorithms.json`


### Step 5 Run the service

From the open terminal with current working directory still set to `communitydetection`
run the following command: 

```bash
java -jar communitydetection-rest-0.7.1-jar-with-dependencies.jar --mode runserver --conf communitydetection.conf
```

### Step 6 Test the service

Open a browser and visit: http://localhost:8081/cd/ 

If successful a swagger page should be displayed.

### Step 7 Use service from CDAPS in Cytoscape

Set the **REST Server (app.baseurl)** to `localhost:8081` as described [here](https://cdaps.readthedocs.io/en/stable/Settings.html#the-first-method)
