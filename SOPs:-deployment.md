# end of sprint deploy procedure
## local testing of dev branch changes across submodules
1 within qed_project repo
    git checkout dev
    git submodule foreach --recursive git checkout dev
    git submodule foreach --recursive git pull origin dev
    pycharm testing
    automated unittesting

2 pull requests for all dev-master different branches
## merge approvals by a qed admin

3 local testing of master branches
    git checkout master
    git submodule foreach --recursive git checkout master
    git submodule foreach --recursive git pull origin master

4 cgi deploy from /www/var/qed
    git checkout master
    git submodule foreach --recursive git checkout master
    git submodule foreach --recursive git pull origin master
