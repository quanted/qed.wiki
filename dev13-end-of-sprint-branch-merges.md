### parent branch pull (repeat for master and staging)
    get checkout dev
    git pull

### if there are submodule issues (repeat for master and staging)
    # sometimes you may have to use git submodule commands
    # if you did not clone --recursive (but only the first time after cloning repo)
    # or if the git clone --recursive was not fully successful 
    # or whenever a new submod is added
    git submodule foreach --recursive git checkout dev
    git submodule update --init --recursive
    git submodule foreach --recursive git status # make sure nothing detached, etc
    
### local recursive updating of qed (repeat for master and staging)
    #everytime
    git submodule foreach --recursive git checkout dev # or some other branch
    #or, if you do not have the branch locally
    #git submodule foreach --recursive git checkout dev origin/dev # or some other branch
    git submodule foreach --recursive git fetch
    git submodule foreach --recursive git pull origin dev # or some other branch
    git submodule foreach --recursive git status