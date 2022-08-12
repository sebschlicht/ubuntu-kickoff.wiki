This document describes how to work with Keepass databases on multiple devices.

## Android

When using Keepass2Android, there are basically two ways of opening the database:

1. via the Dropbox app
2. via Keepass2Android, using Dropbox as a source and granting KP2A full/limited access to your Dropbox

Using option 1 is safer but less convenient, i.e. requires adhering to a longer, non-intuitive process to avoid file conflicts.
Option 2 is convenient but requires an explicit closing and reopening of the database from time to time.

## Ubuntu to Android

Goal: see changes made with Ubuntu in the Android app

### Reopen and Reload (opened via Dropbox app)

1. change entry on Ubuntu, wait for Dropbox to upload the change
2. open Dropbox on Android, open the file from there
3. sync the database in K2PA, accept the reload

Settings:

* no caching @android
* auto-save + -reload @ubuntu

### Reload (opened via Keepass2Android)

1. change entry on Ubuntu, wait for Dropbox to upload the change
2. sync the database on Android, accept the reload

Settings:

* no caching @android
* auto-save + -reload @ubuntu

### Tried approaches (insufficient)

* syncing the database in the app without reopening the new file via Dropbox will not show the change
* opening the database via Dropbox without syncing the database before will not show the change

## Ubuntu after Android

Goal: perform changes on Ubuntu after changes made with Android

### Reopen and Reload (opened via Dropbox app)

1. open Dropbox on Android, open the file from there
2. sync the database, accept reloading if asked
3. change entry on Android, wait for Dropbox to upload the change
4. wait for auto-reload on Ubuntu
5. change entry on Ubuntu, wait for Dropbox to upload the change
6. open Dropbox on Android, open the file from there
7. sync the database, accept the reload
8. repeat from step 5 as needed

Settings:

* no caching @android
* auto-save + -reload @ubuntu

### Reopen and Reload (opened via Keepass2Android)

1. open KP2A and sync the database, accept reloading if asked
2. change entry on Android, wait for Dropbox to upload the change
3. wait for auto-reload on Ubuntu
4. change entry on Ubuntu, wait for Dropbox to upload the change
5. sync the database on Android, accept the reload
6. repeat from step 4 if needed

Settings:

* no caching @android
* auto-save + -reload @ubuntu

## Android after Ubuntu

Goal: perform changes on Android after changes made with Ubuntu

### Reopen and Reload (opened via Dropbox app)

1. change entry on Ubuntu, wait for Dropbox to upload the change
2. open Dropbox on Android, open the file from there
3. sync the database in K2PA, accept the reload
4. change entry on Android, wait for Dropbox to upload the change
5. wait for auto-reload on Ubuntu
6. repeat from step 2 as needed

[i] results in conflicted copy when repeating intuitively from step 4

Settings:

* no caching @android
* auto-save + -reload @ubuntu

### Reopen and Reload (opened via Keepass2Android)

1. change entry on Ubuntu, wait for Dropbox to upload the change
2. sync the database on Android, accept the reload
3. change entry on Android, wait for Dropbox to upload the change
4. wait for auto-reload on Ubuntu
5. intuitively repeat from step 3 as needed

Settings:

* no caching @android
* auto-save + -reload @ubuntu

### Tried approaches (insufficient)

* performing multiple changes in the Android app (no caching) without reopening the database results in a conflicted copy
* using an internal database copy on Android requires a manual dropbox export after changes and has no reload function
* syncing a cached database does not work for a database that already has been opened, until closed explicitly
