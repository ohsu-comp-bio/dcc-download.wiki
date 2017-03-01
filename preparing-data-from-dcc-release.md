## Preparing dcc-download

### Data

Moving data created from dcc-release to dcc-download.
A script for these steps exists in [euler/util](https://github.com/ohsu-comp-bio/euler/blob/nginx/util/release2download.sh)

#### Directories layout

`dcc-download` has two high-level purposes:  
* serving data created by dcc-release for the portal's 'release' page
* serving data create by dcc-release for the dcc-download-import utility via the https://download.icgc.org/exports/release<release_number>.tar endpoint

These are two very different use cases, fed by different data.  Data for both use cases are populated manually, prompted by a successful dcc-release export step.


_Data Releases_

![image](https://cloud.githubusercontent.com/assets/47808/23477174/0554193e-fe72-11e6-987c-7cc05dc14159.png)


The download server data input directory (`job.inputDir` option in the [configuration file](https://github.com/icgc-dcc/dcc-download/blob/develop/dcc-download-server/src/main/resources/application.yml)) has the following structure:

```shell
.
├── README.txt
└── release_23
    ├── data
    ├── headers
    ├── projects_files
    ├── README.txt
    └── summary_files
```

where

 - `data` directory contains compressed clinical files. 
 - `headers` directory contains header files for the clinical files.
 - `project_files` static files in a release [Projects](https://dcc.icgc.org/releases/current/Projects) directory. E.g. a `README.txt` file.
 - `summary_files` static files in a release [Summary](https://dcc.icgc.org/releases/current/Summary) directory. E.g. `simple_somatic_mutation.aggregated.vcf.gz` file.


_Export_

The download server data input directory (`exports.exportsPath` option in the [configuration file](https://github.com/icgc-dcc/dcc-download/blob/develop/dcc-download-server/src/main/resources/application.yml#L37-L38
)) has the following structure:

```shell
└── es_export
    ├── YYYY_diagram.tar.gz
    ├── YYYY_donor-centric.tar.gz
    ├── YYYY_donor-text.tar.gz
    ├── YYYY_donor.tar.gz
    ├── YYYY_drug-centric.tar.gz
    ├── YYYY_drug-text.tar.gz
    ├── YYYY_gene-centric.tar.gz
    ├── YYYY_gene-set-text.tar.gz
    ├── YYYY_gene-set.tar.gz
    ├── YYYY_gene-text.tar.gz
    ├── YYYY_gene.tar.gz
    ├── YYYY_mutation-centric.tar.gz
    ├── YYYY_mutation-text.tar.gz
    ├── YYYY_observation-centric.tar.gz
    ├── YYYY_project-text.tar.gz
    ├── YYYY_project.tar.gz
    └── YYYY_release.tar.gz
```
Where YYYY is the tag assigned by dcc-release



#### dcc-download setup

First, using the hdfs utility, we'll setup a root directory with two children:

TARGET_HDFS_PATH=my-release
$TARGET_HDFS_PATH/download
$TARGET_HDFS_PATH/es_export

Then, we'll ensure that dcc-download/conf/application.yml reflects those paths

```
...
exports:
  exportsPath: /my-release/es_export
...
job:
  inputDir: /my-release/download
```

The following script automates the process somewhat:

```script

# based on https://discuss.icgc.org/t/handoff-between-dcc-release-and-dcc-download/125/9

# Update download server data
# For a release directory layout refer to the download server documentation: https://github.com/icgc-dcc/dcc-download/tree/develop/dcc-download-server#directories-layout

# dcc-release populated
SOURCE_HDFS_PATH=/dcc-release/work-icgc312-download
# dcc-download path
TARGET_HDFS_PATH=/my-release
# new release number
RELEASE_NUMBER=97


# setup ensure target exists
hdfs dfs -test -d $TARGET_HDFS_PATH && echo 'dir exists '$TARGET_HDFS_PATH || hdfs dfs -mkdir -p $TARGET_HDFS_PATH
hdfs dfs -test -d $TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER && echo 'dir exists '$TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER || hdfs dfs -mkdir -p $TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER


# Used by dcc-download-import
# setup ensure target exists
hdfs dfs -test -d $TARGET_HDFS_PATH/es_export && echo 'dir exists '$TARGET_HDFS_PATH'/export/es_export' || hdfs dfs -mkdir -p $TARGET_HDFS_PATH/es_export
# First, update Elasticsearch export archives:
# backup our existing es index dir, if it exists
hdfs dfs -test -d $TARGET_HDFS_PATH/es_export  && hdfs dfs -mv $TARGET_HDFS_PATH/es_export $TARGET_HDFS_PATH/es_export.bak
# mv new es index dir
hdfs dfs -mv $SOURCE_HDFS_PATH/es_export $TARGET_HDFS_PATH/es_export
# remove our backup
hdfs dfs -rm -r -skipTrash $TARGET_HDFS_PATH/es_export.bak



# Secondly, move release clinical download files and prepare the standard directory layout:
hdfs dfs -mv $SOURCE_HDFS_PATH/export/* $TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER
hdfs dfs -mkdir $TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER/{projects_files,summary_files}
hdfs dfs -mv $SOURCE_HDFS_PATH/simple_somatic_mutation.aggregated.vcf.gz $TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER/summary_files

# Next, update/add README.txt files:
echo 'TEST ROOT README RELEASE:'$RELEASE_NUMBER > /tmp/README.txt
hdfs dfs -put -f /tmp/README.txt $TARGET_HDFS_PATH/download/README.txt

echo 'TEST RELEASE README RELEASE:'$RELEASE_NUMBER > /tmp/README.txt
hdfs dfs -put /tmp/README.txt $TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER/README.txt

echo 'TEST PROJECT FILES README RELEASE:'$RELEASE_NUMBER > /tmp/README.txt
hdfs dfs -put /tmp/README.txt $TARGET_HDFS_PATH/download/release_$RELEASE_NUMBER/projects_files/README.txt



# Lastly, trigger the download server to load the latest release files in memory:
# execute this from the same server dcc-download installed in
# see
# download.server:
#   adminUser: xxxx
#   adminPassword: yyyy
DOWNLOAD_SERVER=localhost:9092
DOWNLOAD_ADMIN_CREDENTIALS=xxxx:yyyy
curl -k -XPUT http://$DOWNLOAD_SERVER/srv-info/release/release_$RELEASE_NUMBER -u $DOWNLOAD_ADMIN_CREDENTIALS

```





