# Parallel GAMIT (PG) Wiki!
## Getting started:
1. Make sure that python2.7.13 is activated!
    * ‘source activate py2’ on capybara
2. Mirror the working directory onto all of your desired nodes and make sure that the folder where the command is run from is accessible! Specifically you need to have permissions to create the production folder. This folder is created when the Parallel Python server program is run. This execution has to be done locally in the executing node.
3. Make sure that the shared drive is mounted!
    * From the terminal:
    * mkdir /tmp/UsersDrive/
    * mount -t afp "afp://[username]:[password]@[hostname]/[diskname]" /tmp/UsersDrive/
    * Unmount with umount /tmp/UsersDrive

## Some definitions:
* Archive: set of standard unix file structure directories where the  RINEX files live. These are accessible to unix.
* Database: is the set of PostgreSQL files that are protected, and generally not understandable or available directly from unix, you have to go through the database program.
* Gatekeeper: Python program that is used to "link" the archive and the database. Nothing goes into the archive without creating a record in the database. The gatekeeper consists of the following parts:
    * pyArchiveService.py
    * pyScanArchive.py
    * Each one is described in the program flow section.
* Metadata: the information associated with the station (station information) but not the daily coordinate itself.

## Program flow

### pyArchiveService.py

This program is responsible for scanning the repository for new RINEX files. It tries to match each file to a particular network-station pair using the coordinate obtained from the file (either using PPP or pseudorange positioning). The logic works as follows:
