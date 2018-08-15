### aws saic deploy

Deployed at  [edap-cluster](https://qedinternal.edap-cluster.com)  

For Pram, most of the Terrestrial Models run (all but AgDrift), both Aquatic Models run and some of the Beta Models run.  There still seems to be some dependencies from how SAM was running and now SAM2 is trying to run. 

A brief run down of what was done is listed below:

1.	Created Cloudformation scripts to automate the stand up of:
    *	Subnets
        1. 2 public subnets
        2. 2 private subunets
    *	EFS (network attached storage)
    *	Application Load balancer
    *	ECS instance (Elastic Container Service, Docker)
    *	Container stack of the 6 docker instances
    *	DNS entry is created for qedinternal.edap-cluster.com 
2.	On creation of the ECS instance the following is boot strapped in
    *	Mounts the EFS share to the ECS instance
    *	Copies the following files for replacement.
        *	Nginx.conf
        *	Parameters.py
        *	Sam_exe.py
        *	Secret_key_django_dropbox.txt
    *	If we flag the build out to include a full rebuild
        *	It issues the git clone command on the qed_pram.git repo
        *	Runs through the submodule build out process for the dev submodules
    iii.	Replaces the files from 2.b above
iv.	Finds and replaces all qedinternal.epa.gov with qedinternal.edap-cluster.com
v.	Finds and replaces all qed.epa.gov with qed.edap-cluster.com
vi.	Builds the qed_dejango app and pushes it to ECR (Elastic Container Repository)
vii.	Builds the qed_nginx app and pushes it to ECR
viii.	Builds the qed_flask app and pushes it to ECR.
ix.	Redis, and Mongo have ECR images as well but they do not need a build
x.	Creates the following folders for mapping to volumes
1.	Mongodb
2.	Certs
3.	Collected_static
4.	Preprocessed
5.	Qed_basins
6.	Qed_pram
7.	Results
xi.	Lastly it adds a health.html file to the collected_static folder for the load balancer’s health check.

SAIC can do more to make this app run better and more cost effective in AWS.  Their quick assessment of whatcould be done:
  
1.	Separate out Mongo and Redis being the easiest.  
2.	Possibly substitute Redis with AWS’s caching service.
3.	Move the EFS instance to use S3 with Storage Gateway.
4.	Make qed_dejango, qed_flask, and qed_celery a bit more loosely coupled so they can independently scale.
5.	Another consideration could be to using AWS’s SQS for long running task and design the workers around it since it would scale better than an internally managed celery process.




### azure 

This is intended to be the home of non-dockerized services and also test environments.

working on access, 1 linux and 1 windows box in the environment


### aws analytics

aws could access requires EPA PIV card or LAN ID with 2-factor authentication.

The url for accessing the notebooks is here:  https://anote.edap-cluster.com

There is an overview of the notebooks environment here:  https://usepa.sharepoint.com/sites/oei_Work/edapservicecenter/SitePages/Analytics%20Notebooks.aspx

Info on accessing the environment here:
https://usepa.sharepoint.com/sites/oei_Work/edapservicecenter/SitePages/Accessing%20Notebooks.aspx

and some additional resources here:
https://usepa.sharepoint.com/sites/oei_Work/edapservicecenter/SitePages/Jupyter%20and%20Python%20Resources.aspx

