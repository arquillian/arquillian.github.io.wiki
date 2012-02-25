Release [comp] [version]

Jira:

* find smallest [comp]_x.x.x.next version in Jira
    * if any issues assigned to version are 'Resolved' we have something to release
* create new version [comp]_[version]
* create new issue with fix version [comp]_[version]: Prepare [comp] [version] Release
* update all 'Resolved' issues on [comp]_x.x.x.next to fixed version [version]

Maven:

* find current version x.x.x.Final-SNAPSHOT
* run maven release .....