# Prepare kops dev env	

## 1. Apply ec2 using default vpc and default security
## 2. Install python3
```
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.8
sudo apt install python3.8-venv
python3 --version
```

## 3. Install awscli
```
sudo apt-get update
sudo curl https://s3.amazonaws.com/aws-cli/awscli-bundle.zip -o awscli-bundle.zip
sudo apt install unzip python
unzip awscli-bundle.zip
sudo /usr/bin/python3 awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
```

## 4. Install kubectl
```
sudo curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
sudo chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
```

## 5. Install Kops
```
sudo curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
sudo chmod +x kops-linux-amd64
sudo sudo mv kops-linux-amd64 /usr/local/bin/kops
```


# Starting Kubernetes cluster using kops
## 1. Create an IAM Role
 with Route53, EC2, IAM, and S3 full access and Attach IAM role to dev machines
## 2. Config aws
```
aws configure
```
## 3. Create a Route53 Private hosted zone
 ([fwtest1.com](http://fwtest1.com/) in this notes). you can create a Public hosted zone if you have a domain. 

_**Hosted zone Tips**_ : Tried public hosted zone including [centaurusinfra.io](http://centaurusinfra.io/) (existing public web server) and [fwtest.com](http://fwtest.com/) (created by me), both failed with error when run “kops validate cluster --wait 10m” after update cluster
```
W1205 11:15:11.214760   16452 validate_cluster.go:184] (will retry): unexpected error during validation: unable to resolve Kubernetes cluster API URL dns: lookup api.karmadahost.fwtest.com on 127.0.0.53:53: no such host
```

## 4. Create an S3 bucket to store your cluster's state. 
``````````````````````````
aws s3 mb s3://karmadahost.fwtest1.com
export KOPS_STATE_STORE=s3://karmadahost.fwtest1.com
````````````````````````````

## 5. Create cluster

``````````````````````````
kops create cluster --cloud=aws --zones=us-west-1b --name=karmadahost.fwtest1.com --dns-zone=fwtest1.com --dns private
````````````````````````````

Output:
```
Suggestions:
 * list clusters with: kops get cluster
 * edit this cluster with: kops edit cluster karmadahost.fwtest1.com
 * edit your node instance group: kops edit ig --name=karmadahost.fwtest1.com nodes-us-west-1b
 * edit your master instance group: kops edit ig --name=karmadahost.fwtest1.com master-us-west-1b

Finally configure your cluster with: kops update cluster --name karmadahost.fwtest1.com --yes --admin
```

## 6. check status and update config to generate cluster
```
kops get cluster
kops edit cluster [karmadahost.fwtest1.com](http://karmadahost.fwtest1.com/)                          ########update cluster if anything
```
_**sshkey Tips**_: add “sshKeyName: sonya-uswest1’ under Spec:
Sonya-uswest1 can be replaced by your own aws ssh key pairs name. After add this, you can use your key.pem to ssh to cluster EC2
	
```
kops edit ig --name=karmadahost.fwtest1.com nodes-us-west-1b			################update node if anything
kops edit ig --name=karmadahost.fwtest1.com master-us-west-1b 			##########update master if anything
kops update cluster --name karmadahost.fwtest1.com --yes --admin                ########## generate ec2 and create cluster
kops validate cluster --wait 10m 						#########if validate successfully, cluster is ready
```