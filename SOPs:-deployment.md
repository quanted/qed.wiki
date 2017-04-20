# end of sprint deploy procedure
1 local testing of dev branch changes across submodules
* git submodule foreach --recursive git checkout dev
* git submodule foreach --recursive git pull origin dev
* pycharm testing (needs to be automated)

2 pull requests for all dev-master different branches

3 local testing of master branches
* git submodule foreach --recursive git checkout master
* git submodule foreach --recursive git pull origin master

4 cgi deploy from /www/var/qed
* git submodule foreach --recursive git checkout master
* git submodule foreach --recursive git pull origin master
