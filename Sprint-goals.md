__Moved to Confluence page.__

## Sprint 11

* Talk to suggested consultant
* Senthil comes back - update him
* Make a priority list for what needs to be done and 
* Continue with invoicing setup - create files? 

Sprint review: `2021-07-14` (Everyone on vacation? Sprint meeting with Senthil and the others working)

__General__:

__CLI__:

__Web Interface__:

__Issues/Reasons for moving to next sprint__:

*** 

## Sprint 10

* Invoicing setup

Sprint review: `2021-06-30`

__General__:
* Added a `minor tasks` column to the board where I put tasks that need to be done at some point but that shouldn't take too much time and doesn't require me or Senthil --> Can get help from NGI (e.g. Erik, their summer student) with this, when they have time

__CLI__:
* Project listing now has `--usage` option to display GBHours and approximate cost

__Web Interface__:
* Scheduled functions:
    * Performing invoicing (currently: get safespring info - just one file but will be api call, calculate total gbhours from db, calculate percentage of gbhours in unit row, multiply percentage with cost --> this will result in exact cost covered, nothing more nothing less) once a month (?)
    * Delete rows in versions table once a month if they have been invoiced and deleted more than a month ago

__Issues/Reasons for moving to next sprint__:
* Site `sto4` went down soon 2 weeks ago - affects the `intra1` project, not the rest. Have given the others the `alphatest` project keys so that we can still upload (`sto2`). Have contacted Fredric to move `intra1` to something else, e.g. also to `sto2`.

***

## Sprint 9

* IT Security discussions on Crypto key idea

Sprint review: `2021-06-16`

*** 

## Sprint 8

* Testing
* Getting NGI involved in tasks

Sprint review: `2021-06-02`

*** 

## Sprint 7

* Start testing
* Help facilities with issues
* Book Mid-testing meetings
* Get invoicing information from Safespring

Sprint review: `2021-05-19`

**Points: **

__CLI__:
* 

__Web Interface__:
* 

__Issues/Reasons for moving to next sprint__:
* 

***  

## Sprint 6

* Meetings with facilities
* Give facilities system information
* Start testing

Sprint review: `2021-05-05`

***

## Sprint 5

* Contact facilities
* _Encryption/Decryption_
* Key handling
* _Upload in web interface_

Sprint review: `2021-04-21`

**Points: 25 **

__CLI__:
* Encryption and Decryption
* Contact facilities

__Web Interface__:
* 

__Issues/Reasons for moving to next sprint__:
* Key handling - Have started looking into KMSs but there were other more pressing matters to handle before fixing secure key handling, sensitive data will not be handled now, and we still need to get a security consultant -- should give us tips etc on how to best do it. Would waste time if spent more.
* 

***

## Sprint 4

* Encryption/Decryption
* Progress bar for encryption/decryption
* _Project listing in web interface_
* Upload in web interface

Sprint review: `2021-04-07`

**Points: 23**

__CLI__:
* Simplified structure - only threads
* Compression and encryption performed before upload

__Web Interface__:
* 

__Issues/Reasons for moving to next sprint__:
* Decryption - Upload and download kept freezing randomly, had to find the reason --> a lot of work went into fixing this bug.
* Upload in web interface - 

***

## Sprint 3

* Download in CLI (Old -> New)
* Progress bar (Old -> New = `rich`)
* _Listing in web interface_

Sprint review: `2021-03-24`

**Points: 20** 

__CLI__;
* Improved parallel download
* Progress bar: 1. Preparing, 2. Upload (total, summary of all files), 3. For each individual file
* Silent mode -- only 1 and 2 visible

__Web interface__:
* Listing files
* Listing projects -> Sprint 4

__Issues/Reasons for moving to next sprint__:
* 

***

## Sprint 2

* Listing in CLI
* _Listing in web interface_
* _Web interface user authentication_

Sprint review: `2021-03-10`

**Points:** 27

__CLI__: 
* Listing: `ls` command. Projects, files and folders. `rich.tree` used for display. Size display available for files and folders, not for projects (-> `info` command later).
* Delete: `rm` command. Files, folders and all project contents. Tables display errors if there are any. 

__Web Interface__:
* Web interface login method changed to new `argon2id`.
* Listing --> Sprint 3

__Issues/Reasons for moving to next sprint__:
X

***


## Sprint 1

* Listing in web interface
* Web interface user authentication
* CLI user authentication (old -> new)
* CLI Upload (old -> new)

Sprint review: `2021-02-24`

**Points:** 24 (CLI)

__CLI__:
* Increased authentication security
* Improved parallel uploading
* New class types (dataclasses)
* Decorators for common operations

__Web Interface__:
* Listing --> Sprint 2
* Web interface login --> Sprint 2

__Issues/Reasons for moving to next sprint__:
* Worked on listing - passed. No specific issue, just stuck and moved onto authentication instead.
* Authentication - Looking into moving db to docker so that we can have views instead. Need to be able to check allowed methods and roles for the users.
