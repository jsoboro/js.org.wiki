## Sample Study#1. Mountkirk Games- Q1
```
Mountkirk Games wants to set up a real-time analytics platform for their new game. 
The new platform must meet their technical requirements. 
Which combination of Google technologies will meet all of their requirements?

A. Kubernetes Engine, Cloud Pub/Sub, and Cloud SQL
B. Cloud Dataflow, Cloud Storage, Cloud Pub/Sub, and BigQuery 
C. Cloud SQL, Cloud Storage, Cloud Pub/Sub, and Cloud Dataflow
D. Cloud Dataproc, Cloud Pub/Sub, Cloud SQL, and Cloud Dataflow
E. Cloud Pub/Sub, Compute Engine, Cloud Storage, and Cloud Dataproc
```

### Feedback
A is not correct because Cloud SQL is the only storage listed, is limited to 10 TB of storage, and is better suited for transactional workloads. Mountkirk Games needs queries to access at least 30,720 GB of historical data for analytic purposes.

B is correct because:
-Cloud Dataflow dynamically scales up or down, can process data in real time, and is ideal for processing data that arrives late using Beam windows and triggers.
-Cloud Storage can be the landing space for files that are regularly uploaded by users’ mobile devices.
-Cloud Pub/Sub can ingest the streaming data from the mobile users.
BigQuery can query more than 10 TB of historical data.

C is not correct because Cloud SQL is the only storage listed, is limited to 30,720 GB of storage, and is better suited for transactional workloads. Mountkirk Games needs queries to access at least 10 TB of historical data for analytic purposes.

D is not correct because Cloud SQL is limited to 30,720 GB of storage and is better suited for transactional workloads. Mountkirk Games needs queries to access at least 10 TB of historical data for analytics purposes.

E is not correct because Mountkirk Games needs the ability to query historical data. While this might be possible using workarounds, such as BigQuery federated queries for Cloud Storage or Hive queries for Cloud Dataproc, these approaches are more complex. BigQuery is a simpler and more flexible product that fulfills those requirements.

### References
* https://cloud.google.com/sql/docs/quotas#fixed-limits
* https://beam.apache.org/documentation/programming-guide/#windowing
* https://beam.apache.org/documentation/programming-guide/#triggers
* https://cloud.google.com/bigquery/external-data-sources
* https://cloud.google.com/solutions/using-apache-hive-on-cloud-dataproc

***

## Sample Study#1. Mountkirk Games- Q2
```
Mountkirk Games has deployed their new backend on Google Cloud Platform (GCP). 
You want to create a thorough testing process for new versions of the backend before they are released to the public. 
You want the testing environment to scale in an economical way. 
How should you design the process?

A. Create a scalable environment in Google Cloud for simulating production load.
B. Use the existing infrastructure to test the Google Cloud-based backend at scale. 
C. Build stress tests into each component of your application and use resources from the already deployed production backend to simulate load.
D. Create a set of static environments in Google Cloud to test different levels of load—for example, high, medium, and low.
```

### Feedback
A is correct because simulating production load in Google Cloud can scale in an economical way.

B is not correct because one of the pain points about the existing infrastructure was precisely that the environment did not scale well.

C is not correct because it is a best practice to have a clear separation between test and production environments. Generating test load should not be done from a production environment.

D is not correct because Mountkirk Games wants the testing environment to scale as needed. Defining several static environments for specific levels of load goes against this requirement.

### References
* https://cloud.google.com/community/tutorials/load-testing-iot-using-gcp-and-locust
* https://github.com/GoogleCloudPlatform/distributed-load-testing-using-kubernetes

***

## Sample Study#1. Mountkirk Games- Q3
```
Mountkirk Games wants to set up a continuous delivery pipeline. 
Their architecture includes many small services that they want to be able to update and roll back quickly. 
Mountkirk Games has the following requirements:
 (1) Services are deployed redundantly across multiple regions in the US and Europe,
 (2) Only frontend services are exposed on the public internet,
 (3) They can reserve a single frontend IP for their fleet of services,
 and (4) Deployment artifacts are immutable. 
Which set of products should they use?

A. Cloud Storage, Cloud Dataflow, Compute Engine
B. Cloud Storage, App Engine, Cloud Load Balancing
C. Container Registry, Google Kubernetes Engine, Cloud Load Balancing
D. Cloud Functions, Cloud Pub/Sub, Cloud Deployment Manager
```

### Feedback
A is not correct because Mountkirk Games wants to set up a continuous delivery pipeline, not a data processing pipeline. Cloud Dataflow is a fully managed service for creating data processing pipelines.

B is not correct because a Cloud Load Balancer distributes traffic to Compute Engine instances. App Engine and Cloud Load Balancer are parts of different solutions.

C is correct because:
-Google Kubernetes Engine is ideal for deploying small services that can be updated and rolled back quickly. It is a best practice to manage services using immutable containers. -Cloud Load Balancing supports globally distributed services across multiple regions. It provides a single global IP address that can be used in DNS records. Using URL Maps, the requests can be routed to only the services that Mountkirk wants to expose. -Container Registry is a single place for a team to manage Docker images for the services.

D is not correct because you cannot reserve a single frontend IP for cloud functions. When deployed, an HTTP-triggered cloud function creates an endpoint with an automatically assigned IP.

### References
* https://cloud.google.com/sql/docs/quotas#fixed-limits
* https://beam.apache.org/documentation/programming-guide/#windowing
* https://beam.apache.org/documentation/programming-guide/#triggers
* https://cloud.google.com/bigquery/external-data-sources
* https://cloud.google.com/solutions/using-apache-hive-on-cloud-dataproc

***

## Sample Study#1. Dress4Win- Q1
```
For this question, refer to the Dress4Win case study. You are responsible for the security of data
stored in Cloud Storage for your company, Dress4Win. You have already created a set of Google
Groups and assigned the appropriate users to those groups. You should use Google best practices
and implement the simplest design to meet the requirements.
Considering Dress4Win's business and technical requirements, what should you do?

A. Assign custom IAM roles to the Google Groups you created in order to enforce security
requirements.
Encrypt data with a customer-supplied encryption key when storing files in Cloud Storage.
B. Assign custom IAM roles to the Google Groups you created in order to enforce security
requirements.
Enable default storage encryption before storing files in Cloud Storage.
C. Assign predefined IAM roles to the Google Groups you created in order to enforce security
requirements. Utilize Google's default encryption at rest when storing files in Cloud Storage.
D. Assign predefined IAM roles to the Google Groups you created in order to enforce security
requirements. Ensure that the default Cloud KMS key is set before storing files in Cloud Storage.

```

### Feedback

### References
* 

***

## Sample Study#1. Dress4Win- Q2
```
For this question, refer to the Dress4Win case study. To be legally compliant during an audit,
Dress4Win must be able to give insights in all administrative actions that modify the configuration or
metadata of resources on Google Cloud.
What should you do?
A. Use Stackdriver Trace to create a trace list analysis.
B. Use Stackdriver Monitoring to create a dashboard on the project's activity.
C. Enable Cloud Identity-Aware Proxy in all projects, and add the group of Administrators as a
member.
D. Use the Activity page in the GCP Console and Stackdriver Logging to provide the required insight.

```

### Feedback

### References
* 

***

## Sample Study#1. Mountkirk Games- Q1
```
For this question, refer to the Mountkirk Games case study. You are in charge of the new Game
Backend Platform architecture. The game communicates with the backend over a REST API.
You want to follow Google-recommended practices. How should you design the backend?

A. Create an instance template for the backend. For every region, deploy it on a multi-zone managed
instance group. Use an L4 load balancer.
B. Create an instance template for the backend. For every region, deploy it on a single-zone managed
instance group. Use an L4 load balancer.
C. Create an instance template for the backend. For every region, deploy it on a multi-zone managed
instance group. Use an L7 load balancer.
D. Create an instance template for the backend. For every region, deploy it on a single-zone managed
instance group. Use an L7 load balancer.

```

### Feedback

### References
* 

***

## Sample Study#1. Mountkirk Games- Q1
```

```

### Feedback

### References
* 

***

## Sample Study#1. Dress4Win- Q1
```

```

### Feedback

### References
* 

***


## Sample Study#1. TerramEarth- Q1
```

```

### Feedback

### References
* 

***

## Sample Study#3. TerramEarth - Q1
```
Because you do not know every possible future use for the data TerramEarth collects, you have decided to build a system that captures and stores all raw data in case you need it later. 
How can you most cost-effectively accomplish this goal?

A. Have the vehicles in the field stream the data directly into BigQuery.
B. Have the vehicles in the field pass the data to Cloud Pub/Sub and dump it into a Cloud Dataproc cluster that stores data in Apache Hadoop Distributed File System (HDFS) on persistent disks.
C. Have the vehicles in the field continue to dump data via FTP, adjust the existing Linux machines, and use a collector to upload them into Cloud Dataproc HDFS for storage.
D. Have the vehicles in the field continue to dump data via FTP, and adjust the existing Linux machines to immediately upload it to Cloud Storage with gsutil.
```

### Feedback
A is not correct because TerramEarth has cellular service for 200,000 vehicles, and each vehicle sends at least one row (120 fields) per second. This exceeds BigQuery's maximum rows per second per project quota. Additionally, there are 20 million total vehicles, most of which perform uploads when connected by a maintenance port, which drastically exceeds the streaming project quota further.

B is not correct because although Cloud Pub/Sub is a fine choice for this application, Cloud Dataproc is probably not. The question posed asks us to optimize for cost. Because Cloud Dataproc is optimized for ephemeral, job-scoped clusters, a long-running cluster with large amounts of HDFS storage could be very expensive to build and maintain when compared to managed and specialized storage solutions like Cloud Storage.

C is not correct because the question asks us to optimize for cost, and because Cloud Dataproc is optimized for ephemeral, job-scoped clusters, a long-running cluster with large amounts of HDFS storage could be very expensive to build and maintain when compared to managed and specialized storage solutions like Cloud Storage.

D is correct because several load-balanced Compute Engine VMs would suffice to ingest 9 TB per day, and Cloud Storage is the cheapest per-byte storage offered by Google. Depending on the format, the data could be available via BigQuery immediately, or shortly after running through an ETL job. Thus, this solution meets business and technical requirements while optimizing for cost.

### References
* https://cloud.google.com/blog/products/data-analytics/10-tips-for-building-long-running-clusters-using-cloud-dataproc
* https://cloud.google.com/bigquery/quotas#streaming_inserts

***

## Sample Study#3. TerramEarth - Q2
```
Today, TerramEarth maintenance workers receive interactive performance graphs for the last 24 hours (86,400 events) by plugging their maintenance tablets into the vehicle. 
The support group wants support technicians to view this data remotely to help troubleshoot problems. 
You want to minimize the latency of graph loads. How should you provide this functionality?

A. Execute queries against data stored in a Cloud SQL.
B. Execute queries against data indexed by vehicle_id.timestamp in Cloud Bigtable.
C. Execute queries against data stored on daily partitioned BigQuery tables.
D. Execute queries against BigQuery with data stored in Cloud Storage via BigQuery federation.
```
### Feedback
A is not correct because Cloud SQL provides relational database services that are well suited to OLTP workloads, but not storage and low-latency retrieval of time-series data.

B is correct because Cloud Bigtable is optimized for time-series data. It is cost-efficient, highly available, and low-latency. It scales well. Best of all, it is a managed service that does not require significant operations work to keep running.

C is not correct because BigQuery is fast for wide-range queries, but it is not as well optimized for narrow-range queries as Cloud Bigtable is. Latency will be an order of magnitude shorter with Cloud Bigtable for this use.

D is not correct because the objective is to minimize latency, and although BigQuery federation offers tremendous flexibility, it doesn't perform as well as native BigQuery storage, and will have longer latency than Cloud Bigtable for narrow-range queries.

### References
* https://cloud.google.com/bigquery/external-data-sources
* https://cloud.google.com/bigtable/docs/schema-design-time-series#time-series-cloud-bigtable

***

## Sample Study#3. TerramEarth - Q3
```
Your agricultural division is experimenting with fully autonomous vehicles. 
You want your architecture to promote strong security during vehicle operation. 
Which two architecture characteristics should you consider? (choose two)

A. Use multiple connectivity subsystems for redundancy.
B. Require IPv6 for connectivity to ensure a secure address space.
C. Enclose the vehicle’s drive electronics in a Faraday cage to isolate chips.
D. Use a functional programming language to isolate code execution cycles.
E. Treat every microservice call between modules on the vehicle as untrusted.
F. Use a Trusted Platform Module (TPM) and verify firmware and binaries on boot.

```
### Feedback
A is not correct because this improves system durability, but it doesn't have any impact on the security during vehicle operation.

B is not correct because IPv6 doesn't have any impact on the security during vehicle operation, although it improves system scalability and simplicity.

C is not correct because it doesn't have any impact on the security during vehicle operation, although it improves system durability.

D is not correct because merely using a functional programming language doesn't guarantee a more secure level of execution isolation. Any impact on security from this decision would be incidental at best.

E is correct because this improves system security by making it more resistant to hacking, especially through man-in-the-middle attacks between modules.

F is correct because this improves system security by making it more resistant to hacking, especially rootkits or other kinds of corruption by malicious actors.

### References
* https://en.wikipedia.org/wiki/Trusted_Platform_Module

***

## Sample Study#3. TerramEarth - Q4
```
Which of TerramEarth’s legacy enterprise processes will experience significant change as a result of increased Google Cloud Platform adoption?

A. OpEx/CapEx allocation, LAN change management, capacity planning
B. Capacity planning, TCO calculations, OpEx/CapEx allocation 
C. Capacity planning, utilization measurement, data center expansion
D. Data center expansion,TCO calculations, utilization measurement
```
### Feedback
A is not correct because LAN change management processes don't need to change significantly. TerramEarth can easily peer their on-premises LAN with their Google Cloud Platform VPCs, and as devices and subnets move to the cloud, the LAN team's implementation will change, but the change management process doesn't have to.

B is correct because all of these tasks are big changes when moving to the cloud. Capacity planning for cloud is different than for on-premises data centers; TCO calculations are adjusted because TerramEarth is using services, not leasing/buying servers; OpEx/CapEx allocation is adjusted as services are consumed vs. using capital expenditures.

C is not correct because measuring utilization can be done in the same way, often with the same tools (along with some new ones). Data center expansion is not a concern for cloud customers; it is part of the undifferentiated heavy lifting that is taken care of by the cloud provider.

D is not correct because data center expansion is not a concern for cloud customers; it is part of the undifferentiated heavy lifting that is taken care of by the cloud provider. Measuring utilization can be done in the same way, often with the same tools (along with some new ones).

### References
* https://assets.kpmg/content/dam/kpmg/pdf/2015/11/cloud-economics.pdf

***

## Sample Study#3. TerramEarth - Q5
```
You analyzed TerramEarth’s business requirement to reduce downtime and 
 found that they can achieve a majority of time saving by reducing customers’ wait time for parts. 
You decided to focus on reduction of the 3 weeks’ aggregate reporting time. 
Which modifications to the company’s processes should you recommend?

A. Migrate from CSV to binary format, migrate from FTP to SFTP transport, and develop machine learning analysis of metrics.
B. Migrate from FTP to streaming transport, migrate from CSV to binary format, and develop machine learning analysis of metrics. 
C. Increase fleet cellular connectivity to 80%, migrate from FTP to streaming transport, and develop machine learning analysis of metrics.
D. Migrate from FTP to SFTP transport, develop machine learning analysis of metrics, and increase dealer local inventory by a fixed factor.
```
### Feedback
A is not correct because machine learning analysis is a good means toward the end of reducing downtime, but shuffling formats and transport doesn't directly help at all.

B is not correct because machine learning analysis is a good means toward the end of reducing downtime, and moving to streaming can improve the freshness of the information in that analysis, but changing the format doesn't directly help at all.

C is correct because using cellular connectivity will greatly improve the freshness of data used for analysis from where it is now, collected when the machines are in for maintenance. Streaming transport instead of periodic FTP will tighten the feedback loop even more. Machine learning is ideal for predictive maintenance workloads.

D is not correct because machine learning analysis is a good means toward the end of reducing downtime, but the rest of these changes don't directly help at all.


***


## Sample Study#1. TerramEarth- Q6
```
For this question, refer to the TerramEarth case study. Considering the technical requirements, how
should you reduce the unplanned vehicle downtime in GCP?
A. Use BigQuery as the data warehouse. Connect all vehicles to the network and stream data into
BigQuery using Cloud Pub/Sub and Cloud Dataflow. Use Google Data Studio for analysis and
reporting.
B. Use BigQuery as the data warehouse. Connect all vehicles to the network and upload gzip files to a
Multi-Regional Cloud Storage bucket using gcloud. Use Google Data Studio for analysis and reporting.
C. Use Cloud Dataproc Hive as the data warehouse. Upload gzip files to a MultiRegional Cloud
Storage bucket. Upload this data into BigQuery using gcloud. Use Google data Studio for analysis and
reporting.
D. Use Cloud Dataproc Hive as the data warehouse. Directly stream data into prtitioned Hive tables.
Use Pig scripts to analyze data.

```

### Feedback

### References
* 

***

## Etc#1. 
```

Your company wants to deploy several microservices to help their system handle elastic loads. 
Each microservice uses a different version of software libraries. 
You want to enable their developers to keep their development environment 
 in sync with the various production services. 
Which technology should you choose?

A. RPM/DEB
B. Containers
C. Chef/Puppet
D. Virtual machines
```

### Feedback
A is not correct because although OS packages are a convenient way to distribute and deploy libraries, they don't directly help with synchronizing. Even with a common repository, the development environments will probably deviate from production.

B is correct because using containers for development, test, and production deployments abstracts away system OS environments, so that a single host OS image can be used for all environments. Changes that are made during development are captured using a copy on-write filesystem, and teams can easily publish new versions of the microservices in a repository.

C is not correct because although infrastructure configuration as code can help unify production and test environments, it is very difficult to make all changes during development this way.

D is not correct because virtual machines run their own OS, which will eventually deviate in each environment, just as now.

***

## Etc#2. 
```

Your company wants to track whether someone is present in a meeting room reserved for a scheduled meeting. 
There are 1000 meeting rooms across 5 offices on 3 continents. 
Each room is equipped with a motion sensor that reports its status every second. 
You want to support the data ingestion needs of this sensor network. 
The receiving infrastructure needs to account for the possibility 
 that the devices may have inconsistent connectivity. 
Which solution should you design?

A. Have each device create a persistent connection to a Compute Engine instance and write messages to a custom application.
B. Have devices poll for connectivity to Cloud SQL and insert the latest messages on a regular interval to a device specific table.
C. Have devices poll for connectivity to Cloud Pub/Sub and publish the latest messages on a regular interval to a shared topic for all devices. 
D. Have devices create a persistent connection to an App Engine application fronted by Cloud Endpoints, which ingest messages and write them to Cloud Datastore.
```

### Feedback
A is not correct because having a persistent connection does not handle the case where the device is disconnected.

B is not correct because Cloud SQL is a regional, relational database and not the best fit for sensor data. Additionally, the frequency of the writes has the potential to exceed the supported number of concurrent connections.

C is correct because Cloud Pub/Sub can handle the frequency of this data, and consumers of the data can pull from the shared topic for further processing.

D is not correct because having a persistent connection does not handle the case where the device is disconnected.

### References
* https://cloud.google.com/sql/
* https://cloud.google.com/pubsub/

***

## Etc#3. 
```
Your company wants to try out the cloud with low risk. 
They want to archive approximately 100 TB of their log data to the cloud
 and test the serverless analytics features available to them there,
 while also retaining that data as a long-term disaster recovery backup. 
Which two steps should they take? (choose two)

A. Load logs into BigQuery. 
B. Load logs into Cloud SQL.
C. Import logs into Cloud Logging.
D. Insert logs into Cloud Bigtable.
E. Upload log files into Cloud Storage.

```

### Feedback
A is correct because BigQuery is a serverless warehouse for analytics and supports the volume and analytics requirement.

B is not correct because Cloud SQL does not support the expected 100 TB. Additionally, Cloud SQL is a relational database and not the best fit for time-series log data formats.

C is not correct because Cloud Logging is optimized for monitoring, error reporting, and debugging instead of analytics queries.

D is not correct because Cloud Bigtable is optimized for read-write latency and analytics throughput, not analytics querying and reporting.

E is correct because Cloud Storage provides the Coldline and Archive storage classes to support long-term storage with infrequent access, which would support the long-term disaster recovery backup requirement.

### References
* https://cloud.google.com/storage/docs/storage-classes#coldline
* https://cloud.google.com/bigtable/
* https://cloud.google.com/products/operations
* https://cloud.google.com/sql/
* https://cloud.google.com/bigquery/

***

## Etc#4. 
```
You set up an autoscaling managed instance group to serve web traffic for an upcoming launch. 
After configuring the instance group as a backend service to an HTTP(S) load balancer,
 you notice that virtual machine (VM) instances are being terminated and re-launched every minute. 
The instances do not have a public IP address. 
You have verified that the appropriate web response is coming from each instance using the curl command. 
You want to ensure that the backend is configured correctly. What should you do?

A. Ensure that a firewall rule exists to allow source traffic on HTTP/HTTPS to reach the load balancer.
B. Assign a public IP to each instance, and configure a firewall rule to allow the load balancer to reach the instance public IP.
C. Ensure that a firewall rule exists to allow load balancer health checks to reach the instances in the instance group. 
D. Create a tag on each instance with the name of the load balancer. Configure a firewall rule with the name of the load balancer as the source and the instance tag as the destination.
```

### Feedback
A is not correct because the issue to resolve is the VMs being terminated, not access to the load balancer.

B is not correct because this introduces a security vulnerability without addressing the primary concern of the VM termination.

C is correct because health check failures lead to a VM being marked unhealthy and can result in termination if the health check continues to fail. Because you have already verified that the instances are functioning properly, the next step would be to determine why the health check is continuously failing.

D is not correct because the source of the firewall rule that allows load balancer and health check access to instances is defined IP ranges, and not a named load balancer. Tagging the instances for the purpose of firewall rules is appropriate but would probably be a descriptor of the application, and not the load balancer.

### References
* https://cloud.google.com/load-balancing/docs/https/
* https://cloud.google.com/load-balancing/docs/health-check-concepts

***

## Etc#5. 
```
Your organization has a 3-tier web application deployed in the same Google Cloud Virtual Private Cloud (VPC). 
Each tier (web, API, and database) scales independently of the others. 
Network traffic should flow through the web to the API tier, and then on to the database tier. 
Traffic should not flow between the web and the database tier. 
How should you configure the network with minimal steps?

A. Add each tier to a different subnetwork.
B. Set up software-based firewalls on individual VMs.
C. Add tags to each tier and set up routes to allow the desired traffic flow.
D. Add tags to each tier and set up firewall rules to allow the desired traffic flow.

```

### Feedback
A is not correct because the subnetwork alone will not allow and restrict traffic as required without firewall rules.

B is not correct because this adds complexity to the architecture and the instance configuration.

C is not correct because routes still require firewall rules to allow traffic as requests. Additionally, the tags are used for defining the instances the route applies to, and not for identifying the next hop. The next hop is either an IP range or instance name, but in the proposed solution the tiers are only identified by tags.

D is correct because as instances scale, they will all have the same tag to identify the tier. These tags can then be leveraged in firewall rules to allow and restrict traffic as required, because tags can be used for both the target and source.

### References
* https://cloud.google.com/vpc/docs/using-vpc
* https://cloud.google.com/vpc/docs/routes
* https://cloud.google.com/vpc/docs/add-remove-network-tags

***

## Etc#6. 
```
You are designing a large distributed application with 30 microservices. 
Each of your distributed microservices needs to connect to a database backend. 
You want to store the credentials securely. Where should you store the credentials?

A. In the source code
B. In an environment variable
C. In a key management system
D. In a config file that has restricted access through ACLs
```

### Feedback
A is not correct because storing credentials in source code and source control is discoverable, in plain text, by anyone with access to the source code. This also introduces the requirement to update code and do a deployment each time the credentials are rotated.

B is not correct because consistently populating environment variables would require the credentials to be available, in plain text, when the session is started.

C is correct because key management systems generate, use, rotate, encrypt, and destroy cryptographic keys and manage permissions to those keys.

D is not correct because instead of managing access to the config file and updating manually as keys are rotated, it would be better to leverage a key management system. Additionally, there is increased risk if the config file contains the credentials in plain text.

### References
* https://cloud.google.com/kms/
* https://cloud.google.com/secret-manager
* https://cloud.google.com/kubernetes-engine/docs/concepts/secret

***

## Etc#7. 
```
Your customer is moving their corporate applications to Google Cloud. 
The security team wants detailed visibility of all resources in the organization. 
You use Resource Manager to set yourself up as the Organization Administrator. 
Which Cloud Identity and Access Management (Cloud IAM) roles should you give to the security team
 while following Google recommended practices?

A. Organization viewer, Project owner
B. Organization viewer, Project viewer 
C. Organization administrator, Project browser
D. Project owner, Network administrator
```

### Feedback
A is not correct because Project owner is too broad. The security team does not need to be able to make changes to projects.

B is correct because:
-Organization viewer grants the security team permissions to view the organization's display name.
-Project viewer grants the security team permissions to see the resources within projects.

C is not correct because Organization Administrator is too broad. The security team does not need to be able to make changes to the organization.

D is not correct because Project Owner is too broad. The security team does not need to be able to make changes to projects.

### References
* https://cloud.google.com/resource-manager/docs/access-control-org#using_predefined_roles

***

## Etc#8. 
```

To reduce costs, the Director of Engineering has required all developers to move their development infrastructure resources from on-premises virtual machines (VMs) to Google Cloud. These resources go through multiple start/stop events during the day and require state to persist. You have been asked to design the process of running a development environment in Google Cloud while providing cost visibility to the finance department. Which two steps should you take? (choose two)

A. Use persistent disks to store the state. Start and stop the VM as needed.
B. Use the --auto-delete flag on all persistent disks before stopping the VM.
C. Apply VM CPU utilization label and include it in the BigQuery billing export.
D. Use BigQuery billing export and labels to relate cost to groups.
E. Store all state in a Local SSD, snapshot the persistent disks, and terminate the VM.
```

### Feedback
A is correct because persistent disks will not be deleted when an instance is stopped.

B is not correct because the --auto-delete flag has no effect unless the instance is deleted. Stopping an instance does not delete the instance or the attached persistent disks.

C is not correct because labels are used to organize instances, not to monitor metrics.

D is correct because exporting daily usage and cost estimates automatically throughout the day to a BigQuery dataset is a good way of providing visibility to the finance department. Labels can then be used to group the costs based on team or cost center.

E is not correct because the state stored in local SSDs will be lost when the instance is stopped.

### References
* https://cloud.google.com/compute/docs/instances/instance-life-cycle
* https://cloud.google.com/sdk/gcloud/reference/compute/instances/set-disk-auto-delete#--auto-delete
* https://cloud.google.com/sdk/gcloud/reference/compute/instances/create#--disk
* https://cloud.google.com/compute/docs/disks/local-ssd#data_persistence
* https://cloud.google.com/billing/docs/how-to/export-data-bigquery
* https://cloud.google.com/resource-manager/docs/creating-managing-labels

***

## Etc#9. 
```
The database administration team has asked you to help them improve the performance of their new database server running on Compute Engine. 
The database is used for importing and normalizing the company’s performance statistics. 
It is built with MySQL running on Debian Linux. 
They have an n1-standard-8 virtual machine with 80 GB of SSD zonal persistent disk which they can't restart until the next maintenance event. 
What should they change to get better performance from this system as soon as possible and in a cost-effective manner?

A. Increase the virtual machine’s memory to 64 GB.
B. Create a new virtual machine running PostgreSQL.
C. Dynamically resize the SSD persistent disk to 500 GB.
D. Migrate their performance metrics warehouse to BigQuery.

```

### Feedback
A is not correct because increasing the memory size requires a VM restart.

B is not correct because the DB administration team is requesting help with their MySQL instance. Migration to a different product should not be the solution when other optimization techniques can still be applied first.

C is correct because persistent disk performance is based on the total persistent disk capacity attached to an instance and the number of vCPUs that the instance has. Incrementing the persistent disk capacity will increment its throughput and IOPS, which in turn improve the performance of MySQL.

D is not correct because the DB administration team is requesting help with their MySQL instance. Migration to a different product should not be the solution when other optimization techniques can still be applied first.

### References
* https://cloud.google.com/compute/docs/disks/performance
* https://cloud.google.com/compute/docs/disks/#pdspecs

***

## Etc#10. 
```
You need to ensure reliability for your application and operations by supporting reliable task
a scheduling for compute on GCP. Leveraging Google best practices, what should you do?

A. Using the Cron service provided by App Engine, publishing messages directly to a messageprocessing
utility service running on Compute Engine instances.
B. Using the Cron service provided by App Engine, publish messages to a Cloud Pub/Sub topic.
Subscribe to that topic using a message-processing utility service running on Compute Engine
instances.
C. Using the Cron service provided by Google Kubernetes Engine (GKE), publish messages directly to a
message-processing utility service running on Compute Engine instances.
D. Using the Cron service provided by GKE, publish messages to a Cloud Pub/Sub topic. Subscribe to
that topic using a message-processing utility service running on Compute Engine instances.

```

### Feedback

### References
* 

***

## Etc#11. 
```
You are using Cloud CDN to deliver static HTTP(S) website content hosted on a Compute
Engine instance group. You want to improve the cache hit ratio.
What should you do?

A. Customize the cache keys to omit the protocol from the key.
B. Shorten the expiration time of the cached objects.
C. Make sure the HTTP(S) header "Cache-Region" points to the closest region of your users.
D. Replicate the static content in a Cloud Storage bucket. Point CloudCDN toward a load balancer on
that bucket.

```

### Feedback

### References
* 

***

## Etc#12. 
```
You want to automate the creation of a managed instance group and a startup script to install
the OS package dependencies. You want to minimize the startup time for VMs in the instance group.
What should you do?

A. Use Terraform to create the managed instance group and a startup script to install the OS package
dependencies.
B. Create a custom VM image with all OS package dependencies. Use Deployment Manager to create
the managed instance group with the VM image.
C. Use Puppet to create the managed instance group and install the OS package dependencies.
D. Use Deployment Manager to create the managed instance group and Ansible to install the OS
package dependencies.

```

### Feedback

### References
* 

***

## Etc#13. 
```
Your company acquired a healthcare startup and must retain its customers' medical
information for up to 4 more years, depending on when it was created. Your corporate policy is to
securely retain this data, and then delete it as soon as regulations allow.
Which approach should you take?
A. Store the data in Google Drive and manually delete records as they expire.
B. Anonymize the data using the Cloud Data Loss Prevention API and store it indefinitely.
C. Store the data using the Cloud Storage and use lifecycle management to delete files when they
expire.
D. Store the data in Cloud Storage and run a nightly batch script that deletes all expired data.

```

### Feedback

### References
* 

***

## Etc#14. 
```
You have been engaged by your client to lead the migration of their application infrastructure
to GCP. One of their current problems is that the on-premises high performance SAN is requiring
frequent and expensive upgrades to keep up with the variety of workloads that are identified as
follows: 20TB of log archives retained for legal reasons; 500 GB of VM boot/data volumes and
templates; 500 GB of image thumbnails; 200 GB of customer session state data that allows customers
to restart sessions even if off- line for several days.
Which of the following best reflects your recommendations for a cost-effective storage allocation?
A. Local SSD for customer session state data. Lifecycle-managed Cloud Storage for log archives,
thumbnails, and VM boot/data volumes.
B. Memcache backed by Cloud Datastore for the customer session state data. Lifecycle- managed
Cloud Storage for log archives, thumbnails, and VM boot/data volumes.
C. Memcache backed by Cloud SQL for customer session state data. Assorted local SSD-backed
instances for VM boot/data volumes. Cloud Storage for log archives and thumbnails.
D. Memcache backed by Persistent Disk SSD storage for customer session state data. Assorted local
SSD-backed instances for VM boot/data volumes. Cloud Storage for log archives and thumbnails.

```

### Feedback

### References
* 

***

## Etc#15. 
```
You need to design a solution for global load balancing based on the URL path being
requested.
You need to ensure operations reliability and end-to-end in-transit encryption based on Google best
practices.
What should you do?
A. Create a cross-region load balancer with URL Maps.
B. Create an HTTPS load balancer with URL maps.
C. Create appropriate instance groups and instances. Configure SSL proxy load balancing.
D. Create a global forwarding rule. Configure SSL proxy balancing.

```

### Feedback

### References
* 

***

## Etc#16. 
```
All compute Engine instances in your VPC should be able to connect to an Active Directory
server on specific ports. Any other traffic emerging from your instances is not allowed. You want to
enforce this using VPC firewall rules.
How should you configure the firewall rules?
A. Create an egress rule with priority 1000 to deny all traffic for all instances. Create another egress
rule with priority 100 to allow the Active Directory traffic for all instances.
B. Create an egress rule with priority 100 to deny all traffic for all instances. Create another egress
rule with priority 1000 to allow the Active Directory traffic for all instances.
C. Create an egress rule with priority 1000 to allow the Active Directory traffic. Rely on the implied
deny egress rule with priority 100 to block all traffic for all instances.
D. Create an egress rule with priority 100 to allow the Active Directory traffic. Rely on the implied
deny egress rule with priority 1000 to block all traffic for all instances.

```

### Feedback

### References
* 

***

## Etc#17. 
```
Your customer runs a web service used by e-commerce sites to offer product
recommendations to users. the company has begun experimenting with a machine learning model on
Google Cloud Platform to improve the quality of results.
What should the customer do to improve their model's results over time?
A. Export Cloud Machine Learning Engine performance metrics from Stackdriver to BigQuery, to be
used to analyze the efficiency of the model.
B. Build a roadmap to move the machine learning model training from Cloud GPUs to Cloud TPUs,
which offer better results.
C. Monitor Compute Engine announcements for availability of newer CPU architectures, and deploy
the model to them as soon as they are available for additional performance.
D. Save a history of recommendations and results of the recommendations in BigQuery, to be used
as training data.

```

### Feedback

### References
* 

***

## Etc#18. 
```
For this question, refer to the Dress4Win case study. You want to ensure that your on-premises
architecture meets business requirements before you migrate your solution.
What change in the on-premises architecture should you make?
A. Replace RabbitMQ with Google Pub/Sub.
B. Downgrade MySQL to v5.7, which is supported by Cloud SQL for MySQL.
C. Resize compute resources to match predefined Compute Engine machine types.
D. Containerize the micro services and host them in Google Kubernetes Engine.

```

### Feedback

### References
* 

***

## Etc#19. 
```
You have an App Engine application that needs to be updated. You want to test the update
with production traffic before replacing the current application version.
What should you do?
A. Deploy the update using the Instance Group Updater to create a partial rollout, which allows for
canary testing.
B. Deploy the update as a new version in the App Engine application, and split traffic between the
new and current versions.
C. Deploy the update in a new VPC, and use Google's global HTTP load balancing to split traffic
between the update and current applications.
D. Deploy the update as a new App Engine application, and use Google's global HTTP load balancing
to split traffic between the new and current applications.

```

### Feedback

### References
* 

***

## Etc#20. 
```
Your web application uses Google Kubernetes Engine to manage several workloads. One
workload requires a consistent set of hostnames even after pod scaling and relaunches.
Which feature of Kubernetes should you use to accomplish this?
A. StatefulSets
B. Role-based access control
C. Container environment variables
D. Persistent Volumes

```

### Feedback

### References
* 

***

## Etc#21. 
```

```

### Feedback

### References
* 

***

## Etc#11. 
```

```

### Feedback

### References
* 

***

You want your Google Kubernetes Engine cluster to automatically add or remove nodes
based on CPUload.
What should you do?
A. Configure a HorizontalPodAutoscaler with a target CPU usage. Enable the Cluster Autoscaler from
the GCP Console.
B. Configure a HorizontalPodAutoscaler with a target CPU usage. Enable autoscaling on the managed
instance group for the cluster using the gcloud command.
C. Create a deployment and set the maxUnavailable and maxSurge properties. Enable the Cluster
Autoscaler using the gcloud command..
D. Create a deployment and set the maxUnavailable and maxSurge properties. Enable autoscaling on
the cluster managed instance group from the GCP Console.

***

NO.99 Your customer wants to do resilience testing of their authentication layer. This consists of a
regional managed instance group serving a public REST API that reads from and writes to a Cloud SQL
instance.
What should you do?
A. Engage with a security company to run web scrapes that look your users' authentication data om
malicious websites and notify you if any if found.
B. Deploy intrusion detection software to your virtual machines to detect and log unauthorized
access.
C. Schedule a disaster simulation exercise during which you can shut off all VMs in a zone to see how
your application behaves.
D. Configure a red replica for your Cloud SQL instance in a different zone than the master, and then
manually trigger a failover while monitoring KPIs for our REST API.

***

NO.103 Your company is building a new architecture to support its data-centric business focus. You
are responsible for setting up the network. Your company's mobile and web-facing applications will
be deployed on-premises, and all data analysis will be conducted in GCP. The plan is to process and
load 7 years of archived .csv files totaling 900 TB of data and then continue loading 10 TB of data
daily. You currently have an existing 100-MB internet connection.
What actions will meet your company's needs?
A. Compress and upload both achieved files and files uploaded daily using the qsutil -m option.
B. Lease a Transfer Appliance, upload archived files to it, and send it, and send it to Google to
transfer archived data to Cloud Storage. Establish a connection with Google using a Dedicated
Interconnect or Direct Peering connection and use it to upload files daily.
C. Lease a Transfer Appliance, upload archived files to it, and send it, and send it to Google to
transfer archived data to Cloud Storage. Establish one Cloud VPN Tunnel to VPC networks over the
public internet, and compares and upload files daily using the gsutil -m option.
D. Lease a Transfer Appliance, upload archived files to it, and send it to Google to transfer archived
data to Cloud Storage. Establish a Cloud VPN Tunnel to VPC networks over the public internet, and
compress and upload files daily.

***

NO.106 For this question, refer to the TerramEarth case study. You are asked to design a new architecture for
the ingestion of the data of the 200,000 vehicles that are connected to a cellular network. You want
to follow Google-recommended practices.
Considering the technical requirements, which components should you use for the ingestion of the
data?
A. Google Kubernetes Engine with an SSL Ingress
B. Cloud IoT Core with public/private key pairs
C. Compute Engine with project-wide SSH keys
D. Compute Engine with specific SSH keys

***

NO.108 Your company operates nationally and plans to use GCP for multiple batch workloads,
including some that are not time-critical. You also need to use GCP services that are HIPAA-certified
and manage service costs.
How should you design to meet Google best practices?
A. Provisioning preemptible VMs to reduce cost. Discontinue use of all GCP services and APIs that are
not HIPAA-compliant.
B. Provisioning preemptible VMs to reduce cost. Disable and then discontinue use of all GCP and APIs
that are not HIPAA-compliant.
C. Provision standard VMs in the same region to reduce cost. Discontinue use of all GCP services and
APIs that are not HIPAA-compliant.
D. Provision standard VMs to the same region to reduce cost. Disable and then discontinue use of all
GCP services and APIs that are not HIPAA-compliant.

***

NO.124 You need to develop procedures to test a disaster plan for a mission-critical application. You
want to use Google-recommended practices and native capabilities within GCP.
What should you do?
A. Use Deployment Manager to automate service provisioning. Use Activity Logs to monitor and
debug your tests.
B. Use Deployment Manager to automate provisioning. Use Stackdriver to monitor and debug your
tests.
C. Use gcloud scripts to automate service provisioning. Use Activity Logs monitor and debug your
tests.
D. Use gcloud scripts to automate service provisioning. Use Stackdriver to monitor and debug your
tests.

***

NO.125 A development team at your company has created a dockerized HTTPS web application. You
need to deploy the application on Google Kubernetes Engine (GKE) and make sure that the
application scales automatically.
How should you deploy to GKE?
A. Use the Horizontal Pod Autoscaler and enable cluster autoscaling. Use an Ingress resource to loadbalance
the HTTPS traffic.
B. Use the Horizontal Pod Autoscaler and enable cluster autoscaling on the Kubernetes cluster. Use a
Service resource of type LoadBalancer to load-balance the HTTPS traffic.
C. Enable autoscaling on the Compute Engine instance group. Use an Ingress resource to load
balance the HTTPS traffic.
D. Enable autoscaling on the Compute Engine instance group. Use a Service resource of type
LoadBalancer to load-balance the HTTPS traffic.


***

NO.134 You have an application that makes HTTP requests to Cloud Storage. Occasionally the
requests fail with HTTP status codes of 5xx and 429.
How should you handle these types of errors?
A. Use gRPC instead of HTTP for better performance.
B. Implement retry logic using a truncated exponential backoff strategy.
C. Make sure the Cloud Storage bucket is multi-regional for geo-redundancy.
D. Monitor https://status.cloud.google.com/feed.atom and only make requests if Cloud Storage is
not reporting an incident.

***

NO.135 Your architecture calls for the centralized collection of all admin activity and VM system logs
within your project.
How should you collect these logs from both VMs and services?
A. All admin and VM system logs are automatically collected by Stackdriver.
B. Stackdriver automatically collects admin activity logs for most services. The Stackdriver Logging
agent must be installed on each instance to collect system logs.
C. Launch a custom syslogd compute instance and configure your GCP project and VMs to forward all
logs to it.
D. Install the Stackdriver Logging agent on a single compute instance and let it collect all audit and
access logs for your environment.

***

NO.136 Your BigQuery project has several users. For audit purposes, you need to see how many
queries each user ran in the last month.
A. Connect Google Data Studio to BigQuery. Create a dimension for the users and a metric for the
amount of queries per user.
B. In the BigQuery interface, execute a query on the JOBS table to get the required information.
C. Use `bq show' to list all jobs. Per job, use `bq Is' to list job information and get the required
information.
D. Use Cloud Audit Logging to view Cloud Audit Logs, and create a filter on the query operation to get
the required information.

***

NO.140 Your company captures all web traffic data in Google Analytics 260 and stores it in
BigQuery.
Each country has its own dataset. Each dataset has multiple tables. You want analysts from each
country to be able to see and query only the data for their respective countries.
How should you configure the access rights?
A. Create a group per country. Add analysts to their respective country-groups. Create a single group
`all_analysts', and add all country-groups as members. Grant the `all-analysis' group the IAM role of
BigQuery jobUser. Share the appropriate dataset with view access with each respective analyst
country-group.
B. Create a group per country. Add analysts to their respective country-groups. Create a single group
`all_analysts', and add all country-groups as members. Grant the `all-analysis' group the IAM role of
BigQuery jobUser. Share the appropriate tables with view access with each respective analyst
country- group.
C. Create a group per country. Add analysts to their respective country-groups. Create a single group
`all_analysts', and add all country-groups as members. Grant the `all-analysis' group the IAM role of
BigQuery dataViewer. Share the appropriate dataset with view access with each respective analyst
country-group.
D. Create a group per country. Add analysts to their respective country-groups. Create a single group
`all_analysts', and add all country-groups as members. Grant the `all-analysis' group the IAM role of
BigQuery dataViewer. Share the appropriate table with view access with each respective analyst
country-group.

***

NO.147 For this question, refer to the TerramEarth case study. A new architecture that writes all incoming
data to BigQuery has been introduced. You notice that the data is dirty, and want to ensure data
quality on an automated daily basis while managing cost.
What should you do?
A. Set up a streaming Cloud Dataflow job, receiving data by the ingestion process. Clean the data in a
Cloud Dataflow pipeline.
B. Create a Cloud Function that reads data from BigQuery and cleans it. Trigger it. Trigger the Cloud
Function from a Compute Engine instance.
C. Create a SQL statement on the data in BigQuery, and save it as a view. Run the view daily, and save
the result to a new table.
D. Use Cloud Dataprep and configure the BigQuery tables as the source. Schedule a daily job to clean
the data.

***

NO.149 You are developing a globally scaled frontend for a legacy streaming backend data API. This
API expects events in strict chronological order with no repeat data for proper processing.
Which products should you deploy to ensure guaranteed-once FIFO (first-in, first-out) delivery of
data?
A. Cloud Pub/Sub alone
B. Cloud Pub/Sub to Cloud DataFlow
C. Cloud Pub/Sub to Stackdriver
D. Cloud Pub/Sub to Cloud SQL

***

NO.164 You are deploying a PHP App Engine Standard service with SQL as the backend. You want to
minimize the number of queries to the database.
What should you do?
A. Set the memcache service level to dedicated. Create a key from the hash of the query, and return
database values from memcache before issuing a query to Cloud SQL.
B. Set the memcache service level to dedicated. Create a cron task that runs every minute to
populate the cache with keys containing query results.
C. Set the memcache service level to shared. Create a cron task that runs every minute to save all
expected queries to a key called "cached-queries".
D. Set the memcache service level to shared. Create a key called "cached-queries", and return
database values from the key before using a query to Cloud SQL.

***

NO.171 Your company creates rendering software which users can download from the company
website.
Your company has customers all over the world. You want to minimize latency for all your customers.
You want to follow Google-recommended practices.
How should you store the files?
A. Save the files in a Multi-Regional Cloud Storage bucket.
B. Save the files in a Regional Cloud Storage bucket, one bucket per zone of the region.
C. Save the files in multiple Regional Cloud Storage buckets, one bucket per zone per region.
D. Save the files in multiple Multi-Regional Cloud Storage buckets, one bucket per multi-region.

***

NO.174 You need to develop procedures to verify resilience of disaster recovery for remote recovery
using GCP. Your production environment is hosted on-premises. You need to establish a secure,
redundant connection between your on premises network and the GCP network.
What should you do?
A. Verify that Dedicated Interconnect can replicate files to GCP. Verify that direct peering can
establish a secure connection between your networks if Dedicated Interconnect fails.
B. Verify that Dedicated Interconnect can replicate files to GCP. Verify that Cloud VPN can establish a
secure connection between your networks if Dedicated Interconnect fails.
C. Verify that the Transfer Appliance can replicate files to GCP. Verify that direct peering can
establish a secure connection between your networks if the Transfer Appliance fails.
D. Verify that the Transfer Appliance can replicate files to GCP. Verify that Cloud VPN can establish a
secure connection between your networks if the Transfer Appliance fails.
