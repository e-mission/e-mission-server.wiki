If you want a server that scales to many hundreds of users, you need to set up a multi-tier system. The configuration of a system will, of course, depend on your needs, but here's a reference setup that I'm using for the e-mission private data server and the e-mission open data server.

## Number of servers ##

    aws-op-webapp: m5.xlarge, 40GB storage ($90)
    aws-op-analysis: m5.xlarge, 40GB storage ($90)
    aws-op-public: m5.xlarge, 40GB storage ($90) (optional)
    aws-op-database: r4.2xlarge, 3TB, 8GB, 20GB storage ($245+)

## Provisioning ##

The `m5*` servers can be provisioned as a batch using the anaconda AMI
(https://docs.anaconda.com/anaconda/user-guide/tasks/integration/amazon-aws)

The mongodb server is trickier because there is no official AMI. There are a few items in the marketplace that offer a clickable installation of mongodb, but we want to have an encrypted filesystem, so it is unclear that they will work. And they are not the most recent one anyway. So we move on to the manual installation process. Note the 
best practices for storage (PIOPS EBS volumes, separate for data, journal and log)
https://docs.mongodb.com/ecosystem/platforms/amazon-ec2/#deploy-mongodb-ec2

Since we use the default settings, the engine should be WiredTiger, which makes full use of the multiple vCPUs available on EC2.

```
$ mongo
MongoDB shell version v3.4.10
connecting to: mongodb://127.0.0.1:27017
MongoDB server version: 3.4.10
Welcome to the MongoDB shell.
...
> db.serverStatus().storageEngine
{
        "name" : "wiredTiger",
        "supportsCommittedReads" : true,
        "readOnly" : false,
        "persistent" : true
}
```

