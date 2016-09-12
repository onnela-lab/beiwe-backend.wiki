# Beiwe scalability

## Data storage

Beiwe app data are stored as flat files on Amazon Web Services' Simple Storage Service (S3), rather than in a conventional database.  The reason for this is that conventional databases run into scaling issues at certain sizes, specifically when the database grows too large to be stored on a single machine and needs to be "sharded" into multiple pieces that can be run on multiple machines.  Beiwe's flat file storage architecture avoids that problem.

Beiwe generates a massive amount of data; a participant in a study with all data streams turned on could generate about 1 gigabyte of data per month.  Most of that is accelerometer data, since every accelerometer datapoint is about 50 bytes of data, and the accelerometer records about 5 to 100 datapoints per second.  (Other data streams produce less data simply because they record less frequently.)  This means that a study using the accelerometer data stream on 100 participants for 10 months could generate about 1 terabyte of data.

Conventional databases on AWS [can only scale up to about 6 terabytes](https://aws.amazon.com/about-aws/whats-new/2015/06/amazon-rds-increases-storage-limits-to-6TB-for-piops-and-gp2/) before they need to be sharded onto multiple machines, and databases that large [can cost over $2,000 per month](https://aws.amazon.com/rds/pricing/).  Instead, Beiwe uses [Amazon S3](http://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html), which is a file storage service of effectively unlimited capacity, and 6 terabytes of data stored on S3 cost much less: [about $180 per month](https://aws.amazon.com/s3/pricing/).  Instagram stored its billions of photos on Amazon S3 (before Instagram was acquired by Facebook); this allowed Instagram to sign up hundreds of millions of users without having to worry about scaling its data storage.

There are two downsides of storing the data in flat files on S3:

1. You can't run complex queries, like you can with a SQL database.  You can only request blocks of data by date range, participant ID, and data stream type.  To run complex queries, you have to download data blocks from S3, put them in a database, and run queries on that database.

2. Data retrieval from S3 is slower than from a conventional database.  Conventional databases are optimized for in/out data speeds, which are measured in milliseconds.  Pulling an individual file from S3 is closer to a whole second (when you download many gigabytes, it takes minutes, but the bottleneck there is the server, not S3).  When we decided to go with S3, we figured that storing massive amounts of data was more important than optimizing data read speeds.  Also, increasing the amount of Beiwe data stored in S3 should have no effect on data read speeds.

## Server architecture