## Sprint 3

* Download in CLI (Old -> New)
* Progress bar (Old -> New = `rich`)
* __Listing in web interface__

Sprint review: `2020-03-24`

**Points:** 


***

## Sprint 2

* Listing in CLI
* __Listing in web interface__
* __Web interface user authentication__

Sprint review: `2020-03-10`

**Points:** 27

__CLI__: 
* Listing: `ls` command. Projects, files and folders. `rich.tree` used for display. Size display available for files and folders, not for projects (-> `info` command later).
* Delete: `rm` command. Files, folders and all project contents. Tables display errors if there are any. 

__Web Interface__:
* Web interface login method changed to new `argon2id`.
* Listing --> Sprint 3

__Issues/Reasons for moving to next sprint__:
* 

***


## Sprint 1

* Listing in web interface
* Web interface user authentication
* CLI user authentication (old -> new)
* CLI Upload (old -> new)

Sprint review: `2020-02-24`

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
