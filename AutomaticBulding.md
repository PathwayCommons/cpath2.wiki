# Goal #

Put a process in place to automate the fetching of provider data and subsequent rollout of pathwaycommons.org on a regular basis.

# Background #

Currently a semi-automated process is in place to update and push out a new release of pathway commons.  The following background data/data is fetched by running a script:

  * **NCBI** (gen2accession data)
  * **UniProt** (background annotation for human, rodent, fungi)
  * **Reactome**

The following data is manually fetched:

  * **BioGRID** (cannot find ftp server, access download page on [website](http://www.thebiogrid.org/downloads.php))
  * **Cancer Cell Map** (these files do not change)
  * **HPRD** (cannot find ftp server, access download page on [website](http://www.hprd.org/download).  License agreement)
  * **HumanCyc** (cannot find ftp server, access download page on [website](http://humancyc.org/download-flatfiles.shtml).  License agreement)
  * **IMID** (cannot find ftp server, access download page on [website](http://www.sbcny.org/data.htm))
  * **IntAct** (anonymous ftp available [here](ftp://ftp.ebi.ac.uk/pub/databases/intact/current/psi25/))
  * **MINT** (anonymous ftp available [here](ftp://mint.bio.uniroma2.it/pub/release/psi/current/psi25/dataset/))
  * **NCI-PID** (cannot find ftp server, access download page on [website](http://pid.nci.nih.gov/download.shtml))

After the data is fetched, pathwaycommons is pushed out by taking the following steps:

  * initialize the database (via script)
  * import the data (via script)
  * index the data (via script)
  * create snapshot dump
  * deploy snapshot dump
  * create testing war
  * deploy/test testing war
  * create production war
  * deploy production war

# Plan #

Assuming all data sources can be automatically fetched (via wget/ftp or screen scraping), the following tasks need to be completed:

  * update pc\_get\_fresh.sh and add additional datasource for fetching
  * update pc.sh to reflect changes in pc\_get\_fresh.sh
  * create script to create and deploy war
  * create a script to run snapshot dumps and scp of dumps
  * create a deployment script to tie all other scripts together
  * choose a deployment server that will be used for automated building/deployment of pc ( suggest ika, has enough ram to support snapshot dump process)
  * install cpath sources on deployment server
  * create a cron job to run deployment script

Note: Currently we manually test the war to be deployed on a development server prior to deployment.  We need to determine where in the new process these manual tests are to be performed.
