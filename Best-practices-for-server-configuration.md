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

Make sure to use the production best practices for the amazon linux + wired tiger combination. Note that if your are trying to migrate data from an older install, it won't work if the old engine was different.

## Networking ##

Set the firewall on the database server so that incoming connections to the mongodb port (27017) are only from the three servers (`aws-op-webapp`, `aws-op-analysis` and optionally, `aws-op-public`). 

TODO: Update with VPC/subnet information

## Setup auth ##

Even if the network only allows connections from certain hosts, we still need to setup authentication for two reasons:
- as a second level layer of defense
- to support different read-write behavior for different connections if running an exploratory ipython notebook server

TODO: Is this really the architecture we should have? Or should the ipython notebook communicate with the webapp through API calls that retrieve the information?

So we need to setup a user with rw permissions (for analysis and webapp) and optionally, a user with read-only permissions (for the public access).
https://docs.mongodb.com/manual/tutorial/enable-authentication/#create-additional-users-as-needed-for-your-deployment

Make sure to setup the users exactly as described in https://docs.mongodb.com/manual/tutorial/enable-authentication/#create-additional-users-as-needed-for-your-deployment, including setting the `security.authentication` option in `/etc/mongod.conf`, otherwise all users will have all permissions.

```
#security:
security:
  authorization: "enabled"
```
