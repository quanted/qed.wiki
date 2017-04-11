## [ad hoc SOPs](https://docs.google.com/document/d/1LyJTGXG-O5aVYLLtz9A0KoGHitUbZifTHnRVgdIEq0U/edit)

## end of sprint deploy procedure
### local testing of dev branch changes across submodules
* git submodule foreach --recursive git checkout dev
* git submodule foreach --recursive git pull origin dev
* pycharm testing (needs to be automated)

### pull requests for all dev-master different branches

### local testing of master branches
* git submodule foreach --recursive git checkout master
* git submodule foreach --recursive git pull origin master

### cgi deploy from /www/var/qed
* git submodule foreach --recursive git checkout master
* git submodule foreach --recursive git pull origin master

## creating an OEI-owned EPA github repository
Putting the code up to github is pretty straightforward. You can request that it be public when you do so:

1 Email to brandon.valerie@epa.gov

* Valerie – we’d like a new private/public dev repo created; “proposed_repo_name”, owner is Owner name; read/write access for:

* FirstName LastName
* LastName.FirstName@epa.gov
* github_username

* as many users as you need

* Please let me know if you need anything further; thanks.

2 To make it public, email from branch chief forwarded to brandon.valerie@epa.gov
* Hi BC- 
* Can you approve our request to make the usepa/reponame repo public. Valerie Brandon will need an email stating that:
“I approve of your request to make the proposed_repo_name GitHub repository a public repository”
etc..
