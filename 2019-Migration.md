## Goals

Replace the current production version of the Prior Art Archive (v1) with a version that
exclusively uses MIT controlled infrastructure to power the user experience (v2).

## CI
Development and production are set up to continuously deploy based on what exists in the master and dev branches today.

## Tasks
The specific github issues required for this migration are captured in the [v2 Deployment milestone](https://github.com/prior-art-archive/priorartarchive.org/milestone/1).  Also listing them here would be redundant and would likely get stale fast; but if you want to refer to an issue you can do so (
[#1](/prior-art-archive/priorartarchive.org/issues/1) 
[#2](/prior-art-archive/priorartarchive.org/issues/2) )

* Achieve feature parity between v1 and v2
* Remove in-code version references
* Use database migrations
* Manual testing of the v2 feature set, coord w/ Cisco
* Migrate data from v1 to v2

## Timeline

* May 2019: Achieve baseline feature parity
* June 2019: DB migrations, testing, data migration, deployment