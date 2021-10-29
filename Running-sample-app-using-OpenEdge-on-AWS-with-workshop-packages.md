### Requirements
* Progress Configuration File (progress.cfg)

### Create AWS Cloud9 for Development
1. Access the AWS Cloud9 console at https://console.aws.amazon.com/cloud9/home/.
1. Click **Create environment**.
1. Enter a name.
1. Click **Next step**.
1. Use defaults.
1. Click **Next step**.
1. Click **Create environment**.

### Steps
1. Open a New Terminal using **Window --> New Terminal**. (The working directory will be ~/environment)
1. Copy progress.cfg to ~/environment/
1. RUN `wget https://openedge-on-aws-workshop.s3.amazonaws.com/download_and_deploy.sh`
1. Edit Private Bucket name in script download_and_deploy.sh.
1. RUN `chmod +x download_and_deploy.sh`
1. RUN `./download_and_deploy.sh`
1. Run the [OpenEdge on AWS Quick Start](https://aws.amazon.com/quickstart/architecture/progress-openedge/) using the CloudFormation wizard 

