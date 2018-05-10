## slack

## dockerhub

    https://docs.docker.com/docker-hub/github/
    https://docs.docker.com/docker-hub/github/#creating-an-automated-build

## pyup
Join pyup with your github account: https://pyup.io/ and give it access to your public quanted repos.

We just have one version controlled requirements file that is used by all the projects, it is available from https://pyup.io/account/repos/github/quanted/requirements_qed/

pyup once a week will create pull requests for the dev branch. We can then accept that request at our leisure and check the updated libraries before deploying on dev and ultimately master. This requirements file is incorporated into the docker builds and well as all the django and flask projects. The requirements.txt file for all the django and flask projects is located at https://github.com/quanted/requirements_qed/tree/dev and must be manually set in pycharm.

## travis

## codacy

## code climate

## landscape

