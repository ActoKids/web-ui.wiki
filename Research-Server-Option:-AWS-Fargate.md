# What is AWS Fargate?

AWS Fargate is a new compute engine for Amazon ECS that runs containers without requiring you to deploy or manage the underlying Amazon EC2 instances.

## How to use AWS Fargate?
 AWS Fargate is exposed as a launch type for ECS. It uses an ECS task and service definition
How to setup AWS Fargate: 

### Prerequisites: 
* . An AWS Account 

## Deploying a service with fargate in the console
**Step 1 - Create an ECS Cluster**
1.	Open the ECS console and ensure that Fargate is available in the selected Region (for example, N. Virginia).
2.	 Choose Clusters, Create Cluster.
3.	 Choose Networking only, Next step.
4.	For Cluster name, enter “Fargate”. If you don’t already have a VPC to use, select the Create VPC check box and accept the defaults as well. Choose Create.

**Step 2– Create a task definition, CloudWatch log group, and task execution role**
1.	In the left navigation pane, choose Task Definitions, Create new task definition.
2.	Under Select launch type compatibility, choose FARGATE, Next step.
3.	For Task Definition Name, enter NGINX.
4.	If you had an IAM role for your task, you would enter it in Task Role but you don’t need one for this example.
5.	The Network Mode is automatically set to awsvpc for Fargate
6.	Under Task size, for Task memory, choose 0.5 GB. For Task CPU, enter 0.25.
7.	Choose Add container.
8.	For Container name, enter NGINX.
9.	For Image, put nginx:1.13.9-alpine.
10.	For Port mappings type 80 into Container port.
11.	Choose Add, Create.

**Step 3 – Create an Application Load Balancer**

Sending incoming traffic through a load balancer is often a key piece of making an application both scalable and highly available. It can balance the traffic between multiple tasks, as well as ensure that traffic is only sent to healthy tasks. You can have the service manage the addition or removal of tasks from an Application Load Balancer as they come and go but that must be specified when the service is created. It’s a dependency that you create first.
1.	Open the EC2 console.
2.	In the left navigation pane, choose Load Balancers, Create Load Balancer.
3.	Under Application Load Balancer, choose Create.
4.	For Name, put NGINX.
5.	Choose the appropriate VPC (10.0.0.0/16 if you let ECS create if for you).
6.	For Availability Zones, select both and choose Next: Configure Security Settings.
7.	Choose Next: Configure Security Groups.
8.	For Assign a security group, choose Create a new security group. Choose Next: Configure Routing.
9.	For Name, enter NGINX. For Target type, choose ip.
10.	Choose Next: Register Targets, Next: Review, Create.
11.	Select the new load balancer and note its DNS name (this is the public address for the service).

**Step 4 – Create an ECS service using Fargate**

A service in ECS using Fargate serves a similar purpose to an Auto Scaling group in EC2. It ensures that the needed number of tasks are running both for scaling as well as spreading the tasks over multiple Availability Zones for high availability. A service creates and destroys tasks as part of its role and can optionally add or remove them from an Application Load Balancer as targets as it does so.
1.	Open the ECS console and ensure that that Fargate is available in the selected Region (for example, N. Virginia).
2.	In the left navigation pane, choose Task Definitions.
3.	Select the NGINX task definition that you created and choose Actions, Create Service.
4.	For Launch Type, select Fargate.
5.	For Service name, enter NGINX.
6.	For Number of tasks, enter 1.
7.	Choose Next step.
8.	Under Subnets, choose both of the options.
9.	  For Load balancer type, choose Application Load Balancer. It should then default to the NGINX version that you created earlier. 
10.	 Choose Add to load balancer. 
11.	For Target group name, choose NGINX. 
12.	Under DNS records for service discovery, for TTL, enter 60. 
13.	 Click Next step, Next step, and Create Service. 

