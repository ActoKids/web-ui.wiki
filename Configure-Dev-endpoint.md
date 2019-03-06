This is bucket s3 that Devops team created for me 
![screen shot 2019-03-06 at 12 32 19 am](https://user-images.githubusercontent.com/38090459/53866770-2edf8680-3fa7-11e9-9801-6c6d4ac41b52.png)

 
and now I going to link it to Route 53

Configuring Amazon Route 53 to Route Traffic to a web dev S3 Bucket
To configure Amazon Route 53 to route traffic to an S3 bucket that is configured to host a static website, perform the following procedure.

To route traffic to an S3 bucket

I Sign in to the AWS Management Console and open the Route 53 console at https://console.aws.amazon.com/route53/home?region=us-east-2.
![screen shot 2019-03-04 at 10 44 17 pm](https://user-images.githubusercontent.com/38090459/53785887-d6d55100-3ece-11e9-935d-b0d10c3ead96.png)


In the navigation pane, choose Hosted Zones.
![screen shot 2019-03-06 at 12 35 21 am](https://user-images.githubusercontent.com/38090459/53866915-8aaa0f80-3fa7-11e9-93e1-b774ae298d62.png)


Choose the name of the hosted zone that has the domain name that you want to use to route traffic to Web-Dev S3 bucket.

I Choose to Create Record Set.

Specify the following values:

Name
Enter the domain name that you want to use to route traffic to your S3 bucket. The default value is the name of the hosted zone.

> For example, if the name of the hosted zone is example.com and you want to use acme.example.com to route traffic to your bucket, enter acme.

Type
Choose A – IPv4 address.

Alias
Choose Yes.

Alias Target
In the S3 website endpoints section of the list, I choose the bucket s3-website.us-east-2.amazonaws.com. that you specified for Name.
![screen shot 2019-03-06 at 12 36 31 am](https://user-images.githubusercontent.com/38090459/53866997-b4633680-3fa7-11e9-9547-5cc45c7dfc14.png)

# The Alias Target list includes a bucket only if the bucket meets the following requirements:

# The name of the bucket is the same as the name of the record that you're creating.

# The bucket is configured as a website endpoint.

# The bucket was created by the current AWS account.

Routing Policy: simple 

Evaluate Target Health
Accept the default value of No.

Choose to Create.

Changes generally propagate to all Route 53 servers within 60 seconds. When propagation is done, you'll be able to route traffic to your S3 bucket by using the name of the alias record that you created in this procedure.

This is what i get when i enter dev endpoint in web browser
![screen shot 2019-03-04 at 10 50 01 pm](https://user-images.githubusercontent.com/38090459/53786203-ca9dc380-3ecf-11e9-8685-05e7985d0bc1.png)

