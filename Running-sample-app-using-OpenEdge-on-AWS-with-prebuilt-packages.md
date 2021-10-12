### Requirements
* Progress Configuration File (progress.cfg)
* Key Pair .PEM file (sshkey.pem)
* [optional] Additional files to deploy

### Steps
1. Access the AWS Cloud9 console at https://console.aws.amazon.com/cloud9/home/.
1. Click **Create environment**.
1. Enter a name.
1. Click **Next step**.
1. Use defaults.
1. Click **Next step**.
1. Click **Create environment**.
1. Open a New Terminal using **Window --> New Terminal**. (The working directory will be ~/environment)
1. RUN `git clone https://github.com/progress/openedge-demos.git`
1. RUN `mkdir -p ~/environment/wrk/files_to_include/`
1. Copy progress.cfg and sshkey.pem to ~/environment/wrk/.
1. Copy additional files to deploy to ~/environment/wrk/files_to_include/ (Example: deploy.sh, setReplSets.sh and properties folder)
1. Change working directory to ~/environment/wrk/.
1. RUN `~/environment/openedge-demos/sports-app/scripts/setup_prebuilt.sh <public-bucket-name> <private-bucket-name>`
~~~
~/environment/openedge-demos/sports-app/scripts/setup_prebuilt.sh testpublicbucket12345 testprivatebucket12345 
~~~
1. Edit ~/environment/openedge-demos/sports-app/scripts/create_deployment.sh and update PublicBucket and PrivateBucket to point to your <public-bucket-name> and <private-bucket-name>
1. RUN `~/environment/openedge-demos/sports-app/scripts/create_deployment.sh`

