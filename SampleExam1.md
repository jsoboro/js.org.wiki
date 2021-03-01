# Topic 1


## Links
* https://www.examtopics.com/exams/google/professional-cloud-architect/view/
  * https://www.examtopics.com/discussions/google/view/7212-exam-professional-cloud-architect-topic-1-question-55/
* https://www.memocard.ch/EN/Lernkarten/LernkartenInfo/Info/gcp-professional-cloud-architect-exam/39447952-37aa-4e93-bb43-a1f8b502493d


## Q1
```
Your company's test suite is a custom C++ application that runs tests throughout each day on Linux virtual machines. 
The full test suite takes several hours to complete, running on a limited number of on-premises servers reserved for testing. 
Your company wants to move the testing infrastructure to the cloud,
 to reduce the amount of time it takes to fully test a change to the system, while changing the tests as little as possible.
Which cloud infrastructure should you recommend?
A. Google Compute Engine unmanaged instance groups and Network Load Balancer
B. Google Compute Engine managed instance groups with auto-scaling
C. Google Cloud Dataproc to run Apache Hadoop jobs to process each test
D. Google App Engine with Google StackDriver for logging
```

### Feedback
* Correct Answer: B
* Google Compute Engine enables users to launch virtual machines (VMs) on demand. 
  * VMs can be launched from the standard images or custom images created by users.
  * Managed instance groups offer autoscaling capabilities that allow you to automatically add or remove instances from a managed instance group based on increases or decreases in load. 
  * Autoscaling helps your applications gracefully handle increases in traffic and reduces cost when the need for resources is lower.
* Incorrect Answers:
```
A: There is no mention of incoming IP data traffic for the custom C++ applications.
C: Apache Hadoop is not fit for testing C++ applications. Apache Hadoop is an open-source software framework used for distributed storage and processing of datasets of big data using the MapReduce programming model.
D: Google App Engine is intended to be used for web applications.
Google App Engine (often referred to as GAE or simply App Engine) is a web framework and cloud computing platform for developing and hosting web applications in Google-managed data centers.
```

### References
* https://cloud.google.com/compute/docs/autoscaler/

***

## Q2
```
A lead software engineer tells you that his new application design uses websockets and HTTP sessions
 that are not distributed across the web servers. 
You want to help him ensure his application will run properly on Google Cloud Platform.
What should you do?

A. Help the engineer to convert his websocket code to use HTTP streaming
B. Review the encryption requirements for websocket connections with the security team
C. Meet with the cloud operations team and the engineer to discuss load balancer options
D. Help the engineer redesign the application to use a distributed user session service that does not rely on websockets and HTTP sessions.
```

### Feedback
* Correct Answer: C
* Google Cloud Platform (GCP) HTTP(S) load balancing provides global load balancing for HTTP(S) requests destined for your instances.
The HTTP(S) load balancer has native support for the WebSocket protocol.
* Incorrect Answers:
```
A: HTTP server push, also known as HTTP streaming, is a client-server communication pattern that sends information from an HTTP server to a client asynchronously, without a client request. A server push architecture is especially effective for highly interactive web or mobile applications, where one or more clients need to receive continuous information from the server.
```

### References
* https://cloud.google.com/compute/docs/load-balancing/http/

***

## Q3
```
The application reliability team at your company added a debug feature to their backend service to send all server events to Google Cloud Storage for eventual analysis. 
The event records are at least 50 KB and at most 15 MB and are expected to peak at 3,000 events per second. 
You want to minimize data loss.
Which process should you implement?

A. Append metadata to file body > Compress individual files > Name files with serverName and Timestamp > Create a new bucket if bucket is older than 1 hour and save individual files to the new bucket. Otherwise, save files to existing bucket.
B. Batch every 10,000 events with a single manifest file for metadata > Compress event files and manifest file into a single archive file > Name files using serverName and EventSequence > Create a new bucket if bucket is older than 1 day and save the single archive file to the new bucket. Otherwise, save the single archive file to existing bucket.
C. Compress individual files > Name files with serverName and EventSequence > Save files to one bucket > Set custom metadata headers for each object after saving
D. Append metadata to file body > Compress individual files > Name files with a random prefix pattern > Save files to one bucket
```

### Feedback
* Correct Answer: D
* Compare: B
* Avoid using sequential filenames such as timestamp-based filenames if you are uploading many files in parallel. Files with sequential names are stored consecutively, so they are likely to hit the same backend server. When this happens, throughput is constrained. In order to achieve optimal throughput, add the hash of the sequence number as part of the filename to make it non-sequential. For more information, see Request Rate and Access Distribution Guidelines. Even though Performance is not mentioned -- unlikely the best solution contradicts best practices. So I'd bet on D

### References
* https://cloud.google.com/storage/docs/request-rate
* https://cloud.google.com/storage/docs/best-practices#naming

***

## Q4
```
A recent audit revealed that a new network was created in your GCP project. 
In this network, a GCE instance has an SSH port open to the world. You want to discover this network's origin.
What should you do?

A. Search for Create VM entry in the Stackdriver alerting console
B. Navigate to the Activity page in the Home section. Set category to Data Access and search for Create VM entry
C. In the Logging section of the console, specify GCE Network as the logging section. Search for the Create Insert entry
D. Connect to the GCE instance using project SSH keys. Identify previous logins in system logs, and match these with the project owners list
```

### Feedback
* Correct Answer: C
* Incorrect Answers:
  * A: To use the Stackdriver alerting console we must first set up alerting policies.
  * B: Data access logs only contain read-only operations.
* Audit logs help you determine who did what, where, and when.
* Cloud Audit Logging returns two types of logs:
  *  Admin activity logs
  *  Data access logs: Contains log entries for operations that perform read-only operations do not modify any data, such as get, list, and aggregated list methods.

### References
* 

***

## Q5
```
You want to make a copy of a production Linux virtual machine in the US-Central region. 
You want to manage and replace the copy easily if there are changes in the production virtual machine. 
You will deploy the copy as a new instance in a different project in the US-East region.
What steps must you take?

A. Use the Linux dd and netcat commands to copy and stream the root disk contents to a new virtual machine instance in the US-East region.
B. Create a snapshot of the root disk and select the snapshot as the root disk when you create a new virtual machine instance in the US-East region.
C. Create an image file from the root disk with Linux dd command, create a new virtual machine instance in the US-East region
D. Create a snapshot of the root disk, create an image file in Google Cloud Storage from the snapshot, and create a new virtual machine instance in the US-East region using the image file of the boot disk.
```

### Feedback
* Correct answer: D
* Compare: B

### References
* https://cloud.google.com/compute/docs/instances/create-start-instance#createsnapshot
* https://cloud.google.com/compute/docs/disks/create-snapshots
  * 'You can create snapshots from disks even while they are attached to running instances. Snapshots are global resources, so you can use them to restore data to a new disk or instance within the same project. You can also share snapshots across projects.'
* Answer cannot be B (because even though snapshots can be exposed across different projects, the wording says, select snapshot as the root disk (rather than the boot disk). Answer is D.
* https://cloud.google.com/compute/docs/machine-images#when-to-use
  * Persistent disk snapshot is *not* for instance cloning and replication, but custom image is expected for this action.
* https://cloud.google.com/compute/docs/images/managing-access-custom-images

***

## Q6
```
Your company runs several databases on a single MySQL instance. 
They need to take backups of a specific database at regular intervals. 
The backup activity needs to complete as quickly as possible and cannot be allowed to impact disk performance.
How should you configure the storage?

A. Configure a cron job to use the gcloud tool to take regular backups using persistent disk snapshots.
B. Mount a Local SSD volume as the backup location. After the backup is complete, use gsutil to move the backup to Google Cloud Storage.
C. Use gcs-fuse to mount a Google Cloud Storage bucket as a volume directly on the instance and write backups to the mounted location using mysqldump.
D. Mount additional persistent disk volumes onto each virtual machine (VM) instance in a RAID10 array and use LVM to create snapshots to send to Cloud Storage
```

### Feedback
* Correct Answer: B
  * "When taking regular database backups, be careful not to consume too many persistent disk IOPS. Use the local SSD to stage your backups and then push them to a Cloud Storage bucket."
* Compare Answer: C

### References
* https://github.com/mvarrieur/MySQL-backup-to-Google-Cloud-Storage 
* https://cloud.google.com/storage/docs/gcs-fuse
  * Performance: Cloud Storage FUSE has much higher latency than a local file system. As such, throughput may be reduced when reading or writing one small file at a time. Using larger files and/or transferring multiple files at a time will help to increase throughput. Individual I/O streams run approximately as fast as gsutil.
* https://cloud.google.com/compute/docs/instances/sql-server/best-practices
* https://cloud.google.com/compute/docs/disks/local-ssd#create_local_ssd

***

## Q7
```
You are helping the QA team to roll out a new load-testing tool
 to test the scalability of your primary cloud services that run on Google Compute Engine with Cloud Bigtable.
Which three requirements should they include? Choose 3 answers.

A. Ensure that the load tests validate the performance of Cloud Bigtable
B. Create a separate Google Cloud project to use for the load-testing environment
C. Schedule the load-testing tool to regularly run against the production environment
D. Ensure all third-party systems your services use is capable of handling high load
E. Instrument the production services to record every transaction for replay by the load-testing tool
F. Instrument the load-testing tool and the target services with detailed logging and metrics collection
```

### Feedback
* Correct: A, B, F
* Compare: B, E, F
  * B is Google's recommended practice to create separate projects for each environment, so create load testing project. E - replay load to simulate the real workload scenario. F - measure Service Level Objectives and take proactive actions.

### References
* https://solutioncenter.apexsql.com/load-testing-recording-production-transactions-and-replaying-on-a-test-server/
* https://cloud.google.com/bigtable/docs/performance
  * bigtable can have problems of scalability due to a poor design 

***

## Q8
```
Your customer is moving their corporate applications to Google Cloud Platform. 
The security team wants detailed visibility of all projects in the organization. 
You provision the Google Cloud Resource Manager and set up yourself as the org admin.
What Google Cloud Identity and Access Management (Cloud IAM) roles should you give to the security team?

A. Org viewer, project owner
B. Org viewer, project viewer
C. Org admin, project browser
D. Project owner, network admin
```

### Feedback
* Correct: B

### References
* https://cloud.google.com/iam/docs/using-iam-securely


***

## Q9
```
Your company places a high value on being responsive and meeting customer needs quickly. 
Their primary business objectives are release speed and agility. 
You want to reduce the chance of security errors being accidentally introduced.
Which two actions can you take? Choose 2 answers.

A. Ensure every code check-in is peer reviewed by a security SME
B. Use source code security analyzers as part of the CI/CD pipeline
C. Ensure you have stubs to unit test all interfaces between components
D. Enable code signing and a trusted binary repository integrated with your CI/CD pipeline
E. Run a vulnerability security scanner as part of your continuous-integration /continuous-delivery (CI/CD) pipeline
```

### Feedback
* Correct: B, E


***

## Q10
```
You want to enable your running Google Kubernetes Engine cluster to scale as demand for your application changes.
What should you do?

A. Add additional nodes to your Kubernetes Engine cluster using the following command: gcloud container clusters resize CLUSTER_Name "" -size 10
B. Add a tag to the instances in the cluster with the following command: gcloud compute instances add-tags INSTANCE - -tags enable- autoscaling max-nodes-10
C. Update the existing Kubernetes Engine cluster with the following command: gcloud alpha container clusters update mycluster - -enable- autoscaling - -min-nodes=1 - -max-nodes=10
D. Create a new Kubernetes Engine cluster with the following command: gcloud alpha container clusters create mycluster - -enable- autoscaling - -min-nodes=1 - -max-nodes=10 and redeploy your application
```

### Feedback
* Correct: C

### References
* https://cloud.google.com/sdk/gcloud/reference/container/clusters/resize
* https://cloud.google.com/sdk/gcloud/reference/compute/instances/add-tags
* https://cloud.google.com/sdk/gcloud/reference/alpha/container/clusters/update
* https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-autoscaler

***

## Q11
```
Your marketing department wants to send out a promotional email campaign. 
The development team wants to minimize direct operation management. 
They project a wide range of possible customer responses, from 100 to 500,000 click-through per day. 
The link leads to a simple website that explains the promotion and collects user information and preferences.
Which infrastructure should you recommend? Choose 2 answers.

A. Use Google App Engine to serve the website and Google Cloud Datastore to store user data.
B. Use a Google Container Engine cluster to serve the website and store data to persistent disk.
C. Use a managed instance group to serve the website and Google Cloud Bigtable to store user data.
D. Use a single Compute Engine virtual machine (VM) to host a web server, backend by Google Cloud SQL.
```

### Feedback
* Correct: A, C

### References
* https://cloud.google.com/storage-options/

***

## Q12
```
Your company just finished a rapid lift and shift to Google Compute Engine for your compute needs. 
You have another 9 months to design and deploy a more cloud-native solution. 
Specifically, you want a system that is no-ops and auto-scaling.
Which two compute products should you choose? Choose 2 answers.

A. Compute Engine with containers
B. Google Kubernetes Engine with containers
C. Google App Engine Standard Environment
D. Compute Engine with custom instance types
E. Compute Engine with managed instance groups
```

### Feedback
* Correct: B, C
* B: With Container Engine, Google will automatically deploy your cluster for you, update, patch, secure the nodes.
Kubernetes Engine's cluster autoscaler automatically resizes clusters based on the demands of the workloads you want to run.
* C: Solutions like Datastore, BigQuery, AppEngine, etc are truly NoOps. App Engine by default scales the number of instances running up and down to match the load, thus providing consistent performance for your app at all times while minimizing idle instances and thus reducing cost.
* Note: At a high level, NoOps means that there is no infrastructure to build out and manage during usage of the platform. Typically, the compromise you make with. NoOps is that you lose control of the underlying infrastructure.

### References
* https://www.quora.com/How-well-does-Google-Container-Engine-support-Google-Cloud-Platform%E2%80%99s-NoOps-claim

***

## Q13
```
One of your primary business objectives is being able to trust the data stored in your application. 
You want to log all changes to the application data.
How can you design your logging system to verify authenticity of your logs?

A. Write the log concurrently in the cloud and on premises
B. Use a SQL database and limit who can modify the log table
C. Digitally sign each timestamp and log entry and store the signature
D. Create a JSON dump of each log entry and store it in Google Cloud Storage
```

### Feedback
* Correct: D
* Write a log entry. If the log does not exist, it is created. You can specify a severity for the log entry, and you can write a structured log entry by specifying -- payload-type=json and writing your message as a JSON string: gcloud logging write LOG STRING gcloud logging write LOG JSON-STRING --payload-type=json

### References
* https://cloud.google.com/logging/docs/reference/tools/gcloud-logging

***

## Q14
```
Your company has decided to make a major revision of their API in order to create better experiences for their developers. 
They need to keep the old version of the API available and deployable, while allowing new customers and testers to try out the new API. 
They want to keep the same SSL and DNS records in place to serve both APIs.
What should they do?

A. Configure a new load balancer for the new version of the API
B. Reconfigure old clients to use a new endpoint for the new API
C. Have the old API forward traffic to the new API based on the path
D. Use separate backend pools for each API path behind the load balancer
```

### Feedback
* Correct: D


***

## Q15
```
Your company plans to migrate a multi-petabyte data set to the cloud. 
The data set must be available 24hrs a day. 
Your business analysts have experience only with using a SQL interface.
How should you store the data to optimize it for ease of analysis?

A. Load data into Google BigQuery
B. Insert data into Google Cloud SQL
C. Put flat files into Google Cloud Storage
D. Stream data into Google Cloud Datastore
```

### Feedback
* Correct: A
* BigQuery is Google's serverless, highly scalable, low cost enterprise data warehouse designed to make all your data analysts productive. Because there is no infrastructure to manage, you can focus on analyzing data to find meaningful insights using familiar SQL and you don't need a database administrator. BigQuery enables you to analyze all your data by creating a logical data warehouse over managed, columnar storage as well as data from object storage, and spreadsheets.

### References
* https://cloud.google.com/bigquery/

***

## Q16
```
The operations manager asks you for a list of recommended practices that she should consider when migrating a J2EE application to the cloud.
Which three practices should you recommend? Choose 3 answers.

A. Port the application code to run on Google App Engine
B. Integrate Cloud Dataflow into the application to capture real-time metrics
C. Instrument the application with a monitoring tool like Stackdriver Debugger
D. Select an automation framework to reliably provision the cloud infrastructure
E. Deploy a continuous integration tool with automated testing in a staging environment
F. Migrate from MySQL to a managed NoSQL database like Google Cloud Datastore or Bigtable
```

### Feedback
* Correct: A, D, E

### References
* https://cloud.google.com/appengine/docs/standard/java/tools/uploadinganapp 
* https://cloud.google.com/appengine/docs/standard/java/building-app/cloud-sql

***

## Q17
```
A news feed web service has the following code running on Google App Engine. During peak load, users report that they can see news articles they already viewed.
What is the most likely cause of this problem?
```
![0006100001](https://user-images.githubusercontent.com/5706596/103255435-9fe9fc80-49cc-11eb-8fb4-0025a917e81e.png)
```
A. The session variable is local to just a single instance
B. The session variable is being overwritten in Cloud Datastore
C. The URL of the API needs to be modified to prevent caching
D. The HTTP Expires header needs to be set to -1 stop caching
```

### Feedback
* Correct Answer: A

***

## Q18
```
An application development team believes their current logging tool will not meet their needs for their new cloud-based product. 
They want a better tool to capture errors and help them analyze their historical log data. 
You want to help them find a solution that meets their needs.
What should you do?

A. Direct them to download and install the Google StackDriver logging agent
B. Send them a list of online resources about logging best practices
C. Help them define their requirements and assess viable logging tools
D. Help them upgrade their current tool to take advantage of any new features
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/logging/docs/agent/installation
* https://medium.com/google-cloud/hidden-super-powers-of-stackdriver-logging-ca110dae7e74

***

## Q19
```
You need to reduce the number of unplanned rollbacks of erroneous production deployments in your company's web hosting platform. 
Improvement to the QA/Test processes accomplished an 80% reduction.
Which additional two approaches can you take to further reduce the rollbacks? Choose 2 answers.

A. Introduce a green-blue deployment model
B. Replace the QA environment with canary releases
C. Fragment the monolithic platform into microservices
D. Reduce the platform's dependency on relational database systems
E. Replace the platform's relational database systems with a NoSQL database
```

### Feedback
* Correct Answer: A, C


***

## Q20
```
To reduce costs, the Director of Engineering has required all developers
 to move their development infrastructure resources from on-premises virtual machines(VMs) to Google Cloud Platform. 
These resources go through multiple start/stop events during the day and require state to persist. 
You have been asked to design the process of running a development environment in Google Cloud while providing cost visibility to the finance department. 
Which two steps should you take? Choose 2 answers.

A. Use the - -no-auto-delete flag on all persistent disks and stop the VM
B. Use the - -auto-delete flag on all persistent disks and terminate the VM
C. Apply VM CPU utilization label and include it in the BigQuery billing export
D. Use Google BigQuery billing export and labels to associate cost to groups
E. Store all state into local SSD, snapshot the persistent disks, and terminate the VM
F. Store all state in Google Cloud Storage, snapshot the persistent disks, and terminate the VM
```

### Feedback
* A, D

### References
* official Mock Test
```
A. Use persistent disks to store the state. Start and stop the VM as needed.
B. Use the --auto-delete flag on all persistent disks before stopping the VM.
C. Apply VM CPU utilization label and include it in the BigQuery billing export.
D. Use BigQuery billing export and labels to relate cost to groups.
E. Store all state in a Local SSD, snapshot the persistent disks, and terminate the VM.
```
  * Correct answer: A, D

***

## Q21
```
Your company wants to track whether someone is present in a meeting room reserved for a scheduled meeting. 
There are 1000 meeting rooms across 5 offices on 3 continents. 
Each room is equipped with a motion sensor that reports its status every second. 
The data from the motion detector includes only a sensor ID and several different discrete items of information. 
Analysts will use this data, together with information about account owners and office locations.
Which database type should you use?

A. Flat file
B. NoSQL
C. Relational
D. Blobstore
```

### Feedback
* Correct: B
### References
* Mock Test
```
Your company wants to track whether someone is present in a meeting room reserved for a scheduled meeting. 
There are 1000 meeting rooms across 5 offices on 3 continents. 
Each room is equipped with a motion sensor that reports its status every second. 
You want to support the data ingestion needs of this sensor network. 
The receiving infrastructure needs to account for the possibility that the devices may have inconsistent connectivity. 
Which solution should you design? 

A. Have each device create a persistent connection to a Compute Engine instance and write messages to a custom application.
B. Have devices poll for connectivity to Cloud SQL and insert the latest messages on a regular interval to a device specific table.
C. Have devices poll for connectivity to Cloud Pub/Sub and publish the latest messages on a regular interval to a shared topic for all devices. 
D. Have devices create a persistent connection to an App Engine application fronted by Cloud Endpoints, which ingest messages and write them to Cloud Datastore.
```

* Feedback
  * A is not correct because having a persistent connection does not handle the case where the device is disconnected.
  * B is not correct because Cloud SQL is a regional, relational database and not the best fit for sensor data. Additionally, the frequency of the writes has the potential to exceed the supported number of concurrent connections.
  * C is correct because Cloud Pub/Sub can handle the frequency of this data, and consumers of the data can pull from the shared topic for further processing.
  * D is not correct because having a persistent connection does not handle the case where the device is disconnected.

***

## Q22
```
You set up an autoscaling instance group to serve web traffic for an upcoming launch. 
After configuring the instance group as a backend service to an HTTP(S) load balancer, 
 you notice that virtual machine (VM) instances are being terminated and re-launched every minute. 
The instances do not have a public IP address.
You have verified the appropriate web response is coming from each instance using the curl command. 
You want to ensure the backend is configured correctly. What should you do?

A. Ensure that a firewall rules exists to allow source traffic on HTTP/HTTPS to reach the load balancer.
B. Assign a public IP to each instance and configure a firewall rule to allow the load balancer to reach the instance public IP.
C. Ensure that a firewall rule exists to allow load balancer health checks to reach the instances in the instance group.
D. Create a tag on each instance with the name of the load balancer. Configure a firewall rule with the name of the load balancer as the source and the instance tag as the destination.
```

### Feedback
* Correct: C

### References
* https://cloud.google.com/compute/docs/load-balancing/http/backend-service

***

## Q23
```
You write a Python script to connect to Google BigQuery from a Google Compute Engine virtual machine. 
The script is printing errors that it cannot connect to BigQuery. 
What should you do to fix the script? 

A. Install the latest BigQuery API client library for Python
B. Run your script on a new virtual machine with the BigQuery access scope enabled
C. Create a new service account with BigQuery access and execute your script with that user
D. Install the bq component for gcloud with the command gcloud components install bq.
```

### Feedback
* Correct: C
* Compare: A

### References
* https://cloud.google.com/compute/docs/access/service-accounts 
* https://cloud.google.com/bigquery/docs/python-client-migration

***

## Q24
```
Your customer is moving an existing corporate application to Google Cloud Platform from an on-premises data center. 
The business owners require minimal user disruption. 
There are strict security team requirements for storing passwords. 
What authentication strategy should they use?

A. Use G Suite Password Sync to replicate passwords into Google
B. Federate authentication via SAML 2.0 to the existing Identity Provider
C. Provision users in Google using the Google Cloud Directory Sync tool
D. Ask users to set their Google password to match their corporate password
```

### Feedback
* Correct answer: B

### References
* https://cloud.google.com/solutions/patterns-for-authenticating-corporate-users-in-a-hybrid-environment
* https://cloud.google.com/architecture/identity/federating-gcp-with-active-directory-synchronizing-user-accounts#deciding_what_to_provision
* https://cloud.google.com/architecture/identity/federating-gcp-with-active-directory-configuring-single-sign-on
* https://cloud.google.com/architecture/identity/best-practices-for-federating

***

## Q25
```
Your company has successfully migrated to the cloud and wants to analyze their data stream to optimize operations. 
They do not have any existing code for this analysis, so they are exploring all their options. 
These options include a mix of batch and stream processing, as they are running some hourly jobs and live- processing some data as it comes in.
Which technology should they use for this?

A. Google Cloud Dataproc
B. Google Cloud Dataflow
C. Google Container Engine with Bigtable
D. Google Compute Engine with Google BigQuery
```

### Feedback
* Correct Answer: B

### References
* Cloud Dataflow is a fully-managed service for transforming and enriching data in stream (real time) and batch (historical) modes with equal reliability and expressiveness -- no more complex workarounds or compromises needed.
  * https://cloud.google.com/dataflow/

***

## Q26
```
Your customer is receiving reports that their recently updated Google App Engine application is taking approximately 30 seconds to load for some of their users.
This behavior was not reported before the update.
What strategy should you take?

A. Work with your ISP to diagnose the problem
B. Open a support ticket to ask for network capture and flow data to diagnose the problem, then roll back your application
C. Roll back to an earlier known good release initially, then use Stackdriver Trace and Logging to diagnose the problem in a development/test/staging environment
D. Roll back to an earlier known good release, then push the release again at a quieter period to investigate. Then use Stackdriver Trace and Logging to diagnose the problem
```

### Feedback
* Correct Answer: C

### References
* Stackdriver Logging allows you to store, search, analyze, monitor, and alert on log data and events from Google Cloud Platform and Amazon Web Services(AWS). Our API also allows ingestion of any custom log data from any source. Stackdriver Logging is a fully managed service that performs at scale and can ingest application and system log data from thousands of VMs. Even better, you can analyze all that log data in real time.
  * https://cloud.google.com/logging/

***

## Q27
```
A production database virtual machine on Google Compute Engine has an ext4-formatted persistent disk for data files. 
The database is about to run out of storage space.
How can you remediate the problem with the least amount of downtime?

A. In the Cloud Platform Console, increase the size of the persistent disk and use the resize2fs command in Linux.
B. Shut down the virtual machine, use the Cloud Platform Console to increase the persistent disk size, then restart the virtual machine
C. In the Cloud Platform Console, increase the size of the persistent disk and verify the new space is ready to use with the fdisk command in Linux
D. In the Cloud Platform Console, create a new persistent disk attached to the virtual machine, format and mount it, and configure the database service to move the files to the new disk
E. In the Cloud Platform Console, create a snapshot of the persistent disk restore the snapshot to a new larger disk, unmount the old disk, mount the new disk and restart the database service
```

### Feedback
* Correct Answer: A

### References
* On Linux instances, connect to your instance and manually resize your partitions and file systems to use the additional disk space that you added.
Extend the file system on the disk or the partition to use the added space. If you grew a partition on your disk, specify the partition. If your disk does not have a partition table, specify only the disk ID. sudo resize2fs /dev/[DISK_ID][PARTITION_NUMBER] where [DISK_ID] is the device name and [PARTITION_NUMBER] is the partition number for the device where you are resizing the file system.
   * https://cloud.google.com/compute/docs/disks/add-persistent-disk

***

## Q28
```
Your application needs to process credit card transactions. 
You want the smallest scope of Payment Card Industry (PCI) compliance without compromising the ability
 to analyze transactional data and trends relating to which payment methods are used.
How should you design your architecture? 

A. Create a tokenizer service and store only tokenized data
B. Create separate projects that only process credit card data
C. Create separate subnetworks and isolate the components that process credit card data
D. Streamline the audit discovery phase by labeling all of the virtual machines (VMs) that process PCI data
E. Enable Logging export to Google BigQuery and use ACLs and views to scope the data shared with the auditor
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/solutions/tokenizing-sensitive-cardholder-data-for-pci-dss
  * https://www.sans.org/reading-room/whitepapers/compliance/ways-reduce-pci-dss-audit-scope-tokenizing-cardholder-data-33194
  * Should be Tokenization https://www.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf
* https://cloud.google.com/solutions/pci-dss-compliance-in-gcp#streaming_logs_to_bigquery

***

## Q29
```
You have been asked to select the storage system for the click-data of your company's large portfolio of websites. 
This data is streamed in from a custom website analytics package at a typical rate of 6,000 clicks per minute. 
With bursts of up to 8,500 clicks per second. 
It must have been stored for future analysis by your data science and user experience teams.
Which storage infrastructure should you choose?

A. Google Cloud SQL
B. Google Cloud Bigtable
C. Google Cloud Storage
D. Google Cloud Datastore
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/storage-options/

***

## Q30
```
You are creating a solution to remove backup files older than 90 days from your backup Cloud Storage bucket. 
You want to optimize ongoing Cloud Storage spend. What should you do?

A. Write a lifecycle management rule in XML and push it to the bucket with gsutil
B. Write a lifecycle management rule in JSON and push it to the bucket with gsutil
C. Schedule a cron script using gsutil ls -lr gs://backups/** to find and remove items older than 90 days
D. Schedule a cron script using gsutil ls -l gs://backups/** to find and remove items older than 90 days and schedule it with cron
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/storage/docs/gsutil/commands/lifecycle
* https://cloud.google.com/storage/docs/xml-api/put-bucket-lifecycle
* https://cloud.google.com/storage/docs/json_api/v1/buckets/update

***

## Q31
```
Your company is forecasting a sharp increase in the number and size of Apache Spark and Hadoop jobs being run on your local datacenter. 
You want to utilize the cloud to help you scale this upcoming demand with the least amount of operations work and code change.
Which product should you use?

A. Google Cloud Dataflow
B. Google Cloud Dataproc
C. Google Compute Engine
D. Google Kubernetes Engine
```

### Feedback
* Correct Answer: B


***

## Q32
```
The database administration team has asked you to help them improve the performance of their new database server running on Google Compute Engine. 
The database is for importing and normalizing their performance statistics and is built with MySQL running on Debian Linux. 
They have an n1-standard-8 virtual machine with 80 GB of SSD persistent disk.
What should they change to get better performance from this system?

A. Increase the virtual machine's memory to 64 GB
B. Create a new virtual machine running PostgreSQL
C. Dynamically resize the SSD persistent disk to 500 GB
D. Migrate their performance metrics warehouse to BigQuery
E. Modify all of their batch jobs to use bulk inserts into the database
```

### Feedback
* Correct Answer: C

### Reference
* https://cloud.google.com/compute/docs/disks/performance#performance_by_disk_size
```
A is not reasonable because we are given no information that memory is an issue.
B is not reasonable because it requires an architectural change in the database.
C makes sense because disk throughput is tied to the size of the disk.
D is not reasonable because exporting metrics by itself accomplishes nothing in terms of performance dains.
E may be reasonable but it would require code changes.
```

***

## Q33
```
You want to optimize the performance of an accurate, real-time, weather-charting application. 
The data comes from 50,000 sensors sending 10 readings a second, in the format of a timestamp and sensor reading.
Where should you store the data?

A. Google BigQuery
B. Google Cloud SQL
C. Google Cloud Bigtable
D. Google Cloud Storage
```

### Feedback
* Correct Answer: C

***

## Q34
```
Your company's user-feedback portal comprises a standard LAMP stack replicated across two zones. 
It is deployed in the us-central1 region and uses autoscaled managed instance groups on all layers, except the database. 
Currently, only a small group of select customers have access to the portal. 
The portal meets a 99.99% availability SLA under these conditions. 
However next quarter, your company will be making the portal available to all users, including unauthenticated users. 
You need to develop a resiliency testing strategy to ensure the system maintains the SLA once they introduce additional user load.
What should you do?

A. Capture existing users input, and replay captured user load until autoscale is triggered on all layers. At the same time, terminate all resources in one of the zones
B. Create synthetic random user input, replay synthetic load until autoscale logic is triggered on at least one layer, and introduce "chaos" to the system by terminating random resources on both zones
C. Expose the new system to a larger group of users, and increase group size each day until autoscale logic is triggered on all layers. At the same time, terminate random resources on both zones
D. Capture existing users input, and replay captured user load until resource utilization crosses 80%. Also, derive estimated number of users based on existing user's usage of the app, and deploy enough resources to handle 200% of expected load
```

### Feedback
* Correct Answer: D
* Compare: B

### References
* https://cloud.google.com/solutions/scalable-and-resilient-apps#test_your_resilience

***

## Q35
```
One of the developers on your team deployed their application in Google Container Engine with the Dockerfile below. 
They report that their application deployments are taking too long.
```
![0007300001](https://user-images.githubusercontent.com/5706596/103262994-ec900080-49e9-11eb-9172-ff1bf30326f5.png)
```
You want to optimize this Dockerfile for faster deployment times without adversely affecting the app's functionality.
Which two actions should you take? Choose 2 answers.
A. Remove Python after running pip
B. Remove dependencies from requirements.txt
C. Use a slimmed-down base image like Alpine Linux
D. Use larger machine types for your Google Container Engine node pools
E. Copy the source after the package dependencies (Python and pip) are installed
```
### Feedback
* Correct Answer: C, E

### References
* The speed of deployment can be changed by limiting the size of the uploaded app, limiting the complexity of the build necessary in the Dockerfile, if present, and by ensuring a fast and reliable internet connection.
* Note: Alpine Linux is built around musl libc and busybox. This makes it smaller and more resource efficient than traditional GNU/Linux distributions. A container requires no more than 8 MB and a minimal installation to disk requires around 130 MB of storage. Not only do you get a fully-fledged Linux environment but a large selection of packages from the repository.
  * https://groups.google.com/forum/#!topic/google-appengine/hZMEkmmObDU https://www.alpinelinux.org/about/
* https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

***

## Q36
```
Your solution is producing performance bugs in production that you did not see in staging and test environments. 
You want to adjust your test and deployment procedures to avoid this problem in the future.
What should you do?

A. Deploy fewer changes to production
B. Deploy smaller changes to production
C. Increase the load on your test and staging environments
D. Deploy changes to a small subset of users before rolling out to production
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/solutions/application-deployment-and-testing-strategies#canary_test_pattern

***

## Q37
```
A small number of API requests to your microservices-based application take a very long time. 
You know that each request to the API can traverse many services. 
You want to know which service takes the longest in those cases. 
What should you do? 

A. Set timeouts on your application so that you can fail requests faster
B. Send custom metrics for each of your requests to Stackdriver Monitoring
C. Use Stackdriver Monitoring to look for insights that show when your API latencies are high
D. Instrument your application with Stackdriver Trace in order to break down the request latencies at each microservice
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/trace/docs/quickstart#find_a_trace

***

## Q38
```
During a high traffic portion of the day, one of your relational databases crashes, 
but the replica is never promoted to a master. You want to avoid this in the future.
What should you do?

A. Use a different database
B. Choose larger instances for your database
C. Create snapshots of your database more regularly
D. Implement routinely scheduled failovers of your databases
```

### Feedback
* Correct Answer: D
* Compare: B

### References
* https://cloud.google.com/sql/docs/mysql/replication.
* https://cloud.google.com/sql/docs/mysql/replication/cross-region-replicas

***

## Q39
```
Your organization requires that metrics from all applications be retained for 5 years for future analysis in possible legal proceedings.
Which approach should you use? 

A. Grant the security team access to the logs in each Project
B. Configure Stackdriver Monitoring for all Projects, and export to BigQuery
C. Configure Stackdriver Monitoring for all Projects with the default retention policies
D. Configure Stackdriver Monitoring for all Projects, and export to Google Cloud Storage
```

### Feedback
* Correct: D
* Compare: B
* A and C can be quickly ruled out because none of them is solution for the requirements "retained for 5 years"
* Between B and D, the difference is where to store, BigQuery or Cloud Storage. Since the main concern is extended storing period, D (Correct Answer) is better choice, and the "retained for 5 years for future analysis" further qualifies it, for example, using Coldline storage class.
* With regards of BigQuery, while it is also a low-cost storage, but the main purpose is for analysis. Also, logs stored in Cloud Storage is easy to transport to BigQuery or do query directly against the files saved in Cloud Storage if and whenever needed.

### References
* Stackdriver Logging provides you with the ability to filter, search, and view logs from your cloud and open source application services. Allows you to define metrics based on log contents that are incorporated into dashboards and alerts. Enables you to export logs to BigQuery, Google Cloud Storage, and Pub/Sub.
  * https://cloud.google.com/stackdriver/
  * https://cloud.google.com/solutions/exporting-stackdriver-logging-for-compliance-requirements
* Overview of storage classes, price, and use cases https://cloud.google.com/storage/docs/storage-classes
* Why export logs? https://cloud.google.com/logging/docs/export/
* StackDriver Quotas and Limits for Monitoring https://cloud.google.com/monitoring/quotas
* The BigQuery pricing. https://cloud.google.com/bigquery/pricing

***

## Q40
```
Your company has decided to build a backup replica of their on-premises user authentication PostgreSQL database on Google Cloud Platform. 
The database is 4 TB, and large updates are frequent. 
Replication requires private address space communication.
Which networking approach should you use?

A. Google Cloud Dedicated Interconnect
B. Google Cloud VPN connected to the data center network
C. A NAT and TLS translation gateway installed on-premises
D. A Google Compute Engine instance with a VPN server installed connected to the data center network
```

### Feedback
* Correct Answer: A

### References
* Google Cloud Dedicated Interconnect provides direct physical connections and RFC 1918 communication between your on-premises network and Google's network. Dedicated Interconnect enables you to transfer large amounts of data between networks, which can be more cost effective than purchasing additional bandwidth over the public Internet or using VPN tunnels.
  * https://cloud.google.com/interconnect/docs/details/dedicated
* Benefits:
✑ Traffic between your on-premises network and your VPC network doesn't traverse the public Internet. Traffic traverses a dedicated connection with fewer hops, meaning there are less points of failure where traffic might get dropped or disrupted.
✑ Your VPC network's internal (RFC 1918) IP addresses are directly accessible from your on-premises network. You don't need to use a NAT device or VPN tunnel to reach internal IP addresses. Currently, you can only reach internal IP addresses over a dedicated connection. To reach Google external IP addresses, you must use a separate connection.
✑ You can scale your connection to Google based on your needs. Connection capacity is delivered over one or more 10 Gbps Ethernet connections, with a maximum of eight connections (80 Gbps total per interconnect).
✑ The cost of egress traffic from your VPC network to your on-premises network is reduced. A dedicated connection is generally the least expensive method if you have a high-volume of traffic to and from Google's network.


***

## Q41
```
Auditors visit your teams every 12 months and ask to review all the Google Cloud Identity and Access Management 
 (Cloud IAM) policy changes in the previous 12 months. 
You want to streamline and expedite the analysis and audit process.
What should you do?

A. Create custom Google Stackdriver alerts and send them to the auditor
B. Enable Logging export to Google BigQuery and use ACLs and views to scope the data shared with the auditor
C. Use cloud functions to transfer log entries to Google Cloud SQL and use ACLs and views to limit an auditor's view
D. Enable Google Cloud Storage (GCS) log export to audit logs into a GCS bucket and delegate access to the bucket
```

### Feedback
* Correct Answer: B
* Compare: D

### References
* https://cloud.google.com/blog/products/gcp/best-practices-for-working-with-google-cloud-audit-logging
* https://cloud.google.com/iam/docs/roles-audit-logging#scenario_external_auditors
* https://cloud.google.com/bigquery/docs/table-access-controls-faq
* https://cloud.google.com/solutions/exporting-stackdriver-logging-for-security-and-access-analytics.
* https://cloud.google.com/solutions/exporting-stackdriver-logging-for-compliance-requirements
* https://cloud.google.com/iam/docs/job-functions/auditing#scenario_external_auditors

***

## Q42
```
You are designing a large distributed application with 30 microservices. 
Each of your distributed microservices needs to connect to a database back-end. 
You want to store the credentials securely. Where should you store the credentials?

A. In the source code
B. In an environment variable
C. In a secret management system(OR In a key management system, KMS)
D. In a config file that has restricted access through ACLs
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/kms/
  * https://cloud.google.com/kms/docs/secret-management
* https://cloud.google.com/secret-manager
* https://cloud.google.com/kubernetes-engine/docs/concepts/secret

***

## Q43
```
A lead engineer wrote a custom tool that deploys virtual machines in the legacy data center. 
He wants to migrate the custom tool to the new cloud environment.
You want to advocate for the adoption of Google Cloud Deployment Manager.
What are two business risks of migrating to Cloud Deployment Manager? Choose 2 answers.

A. Cloud Deployment Manager uses Python
B. Cloud Deployment Manager APIs could be deprecated in the future
C. Cloud Deployment Manager is unfamiliar to the company's engineers
D. Cloud Deployment Manager requires a Google APIs service account to run
E. Cloud Deployment Manager can be used to permanently delete cloud resources
F. Cloud Deployment Manager only supports automation of Google Cloud resources
```

### Feedback
* Correct Answer: C, F

### References
* https://cloud.google.com/deployment-manager/docs/best-practices/#automation

***

## Q44
```
A development manager is building a new application. 
He asks you to review his requirements and identify what cloud technologies he can use to meet them. 
The application must:
1. Be based on open-source technology for cloud portability
2. Dynamically scale compute capacity based on demand
3. Support continuous software delivery
4. Run multiple segregated copies of the same application stack
5. Deploy application bundles using dynamic templates
6. Route network traffic to specific services based on URL
Which combination of technologies will meet all of his requirements?

A. Google Kubernetes Engine, Jenkins, and Helm
B. Google Kubernetes Engine and Cloud Load Balancing
C. Google Kubernetes Engine and Cloud Deployment Manager
D. Google Kubernetes Engine, Jenkins, and Cloud Load Balancing
```

### Feedback
* Correct Answer: A
* Compare: D

### References
* https://cloud.google.com/solutions/jenkins-on-kubernetes-engine
* https://cloud.google.com/kubernetes-engine/docs/tutorials/http-balancer
* You can use GKE ingress object to create a HTTP(s) (Layer 7) or NetworkLoadBalancer (TCP layer 4). It is mentioned in the link below that you can use nginx-ingress object for your API(s) hosted in GKE for spreading incoming traffic to Nodes and can specify url based routing .
  * https://cloud.google.com/kubernetes-engine/docs/concepts/network-overview#ext-lb

***

## Q45
```
You have created several pre-emptible Linux virtual machine instances using Google Compute Engine. 
You want to properly shut down your application before the virtual machines are preempted.
What should you do?

A. Create a shutdown script named k99.shutdown in the /etc/rc.6.d/ directory
B. Create a shutdown script registered as a xinetd service in Linux and configure a Stackdriver endpoint check to call the service
C. Create a shutdown script and use it as the value for a new metadata entry with the key shutdown-script in the Cloud Platform Console when you create the new virtual machine instance
D. Create a shutdown script, registered as a xinetd service in Linux, and use the gcloud compute instances add-metadata command to specify the service URL as the value for a new metadata entry with the key shutdown-script-url
```

### Feedback
* Correct Answer: C
* Compare: D

### References
* A startup script, or a shutdown script, is specified through the metadata server, using startup script metadata keys.
  * https://cloud.google.com/compute/docs/startupscript
* Apply a shutdown script to running instances
  * To add a shutdown script to a running instance, follow the instructions in the Applying a startup script to running instances documentation but replace the metadata keys with one of the following keys:
  * shutdown-script: Supply the shutdown script contents directly with this key. Using the gcloud command-line tool, you can provide the path to a shutdown script file, using the --metadata-from-file flag and the shutdown-script metadata key.
  * shutdown-script-url: Supply a Cloud Storage URL to the shutdown script file with this key.
* https://cloud.google.com/compute/docs/shutdownscript

***

## Q46
```
Your organization has a 3-tier web application deployed in the same network on Google Cloud Platform. 
Each tier (web, API, and database) scales independently of the others. 
Network traffic should flow through the web to the API tier and then on to the database tier. 
Traffic should not flow between the web and the database tier.
How should you configure the network?

A. Add each tier to a different subnetwork
B. Set up software based firewalls on individual VMs
C. Add tags to each tier and set up routes to allow the desired traffic flow
D. Add tags to each tier and set up firewall rules to allow the desired traffic flow
```

### Feedback
* Correct Answer: D

### References
* Google Cloud Platform(GCP) enforces firewall rules through rules and tags. GCP rules and tags can be defined once and used across all regions.
  * https://cloud.google.com/docs/compare/openstack/
  * https://aws.amazon.com/it/blogs/aws/building-three-tier-architectures-with-security-groups/
  * https://cloud.google.com/vpc/docs/using-vpc
  * https://cloud.google.com/vpc/docs/routes
  * https://cloud.google.com/vpc/docs/add-remove-network-tags

***

## Q47
```
Your development team has installed a new Linux kernel module on the batch servers in Google Compute Engine (GCE)
 virtual machines (VMs) to speed up the nightly batch process. 
Two days after the installation, 50% of the batch servers failed the nightly batch run. 
You want to collect details on the failure to pass back to the development team.
Which three actions should you take? Choose 3 answers.

A. Use Stackdriver Logging to search for the module log entries
B. Read the debug GCE Activity log using the API or Cloud Console
C. Use gcloud or Cloud Console to connect to the serial console and observe the logs
D. Identify whether a live migration event of the failed server occurred, using in the activity log
E. Adjust the Google Stackdriver timeline to match the failure time, and observe the batch server metrics
F. Export a debug VM into an image, and run the image on a local server where kernel log messages will be displayed on the native screen
```

### Feedback
* Correct Answer: A, C, E


***

## Q48
```
Your company wants to try out the cloud with low risk. 
They want to archive approximately 100 TB of their log data to the cloud and test the analytics features available to them there,
 while also retaining that data as a long-term disaster recovery backup.
Which two steps should you take? Choose 2 answers.

A. Load logs into Google BigQuery
B. Load logs into Google Cloud SQL
C. Import logs into Google Stackdriver
D. Insert logs into Google Cloud Bigtable
E. Upload log files into Google Cloud Storage
```

### Feedback
* Correct Answer: A, E
* A is correct because BigQuery is a serverless warehouse for analytics and supports the volume and analytics requirement.
* B is not correct because Cloud SQL does not support the expected 100 TB. Additionally, Cloud SQL is a relational database and not the best fit for time-series log data formats.
* C is not correct because Cloud Logging is optimized for monitoring, error reporting, and debugging instead of analytics queries.
* D is not correct because Cloud Bigtable is optimized for read-write latency and analytics throughput, not analytics querying and reporting.
* E is correct because Cloud Storage provides the Coldline and Archive storage classes to support long-term storage with infrequent access, which would support the long-term disaster recovery backup requirement.

### References
* https://cloud.google.com/storage/docs/storage-classes#coldline
* https://cloud.google.com/bigtable/
* https://cloud.google.com/products/operations
* https://cloud.google.com/sql/
* https://cloud.google.com/bigquery/

***

## Q49
```
You created a pipeline that can deploy your source code changes to your infrastructure in instance groups for self-healing. 
One of the changes negatively affects your key performance indicator. 
You are not sure how to fix it, and investigation could take up to a week.
What should you do?

A. Log in to a server, and iterate on the fox locally
B. Revert the source code change, and rerun the deployment pipeline
C. Log into the servers with the bad code change, and swap in the previous code
D. Change the instance group template to the previous one, and delete all instances
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/compute/docs/instance-groups/rolling-out-updates-to-managed-instance-groups#rolling_back_an_update

***

## Q50
```
Your organization wants to control IAM policies for different departments independently, but centrally.
Which approach should you take?

A. Multiple Organizations with multiple Folders
B. Multiple Organizations, one for each department
C. A single Organization with Folders for each department
D. A single Organization with multiple projects, each with a central owner
```

### Feedback
* Correct Answer: C

### References
* Folders are nodes in the Cloud Platform Resource Hierarchy. A folder can contain projects, other folders, or a combination of both. You can use folders to group projects under an organization in a hierarchy. For example, your organization might contain multiple departments, each with its own set of GCP resources. Folders allow you to group these resources on a per-department basis. Folders are used to group resources that share common IAM policies. While a folder can contain multiple folders or resources, a given folder or resource can have exactly one parent.
  * https://cloud.google.com/resource-manager/docs/creating-managing-folders

***

## Links
* https://www.examtopics.com/exams/google/professional-cloud-architect/view/20/

***

## Q51
```
You deploy your custom Java application to Google App Engine. 
It fails to deploy and gives you the following stack trace.
What should you do?
```
![0008400001](https://user-images.githubusercontent.com/5706596/103291109-6518b080-4a2e-11eb-86ae-87ea982c4357.png)
```
A. Upload missing JAR files and redeploy your application.
B. Digitally sign all of your JAR files and redeploy your application
C. Recompile the CLoakedServlet class using and MD5 hash instead of SHA1
```

### Feedback
* Correct Answer: B

***

## Q52
```
You are designing a mobile chat application. 
You want to ensure people cannot spoof chat messages, by providing a message were sent by a specific user.
What should you do?

A. Tag messages client side with the originating user identifier and the destination user.
B. Encrypt the message client side using block-based encryption with a shared key.
C. Use public key infrastructure (PKI) to encrypt the message client side using the originating user's private key.
D. Use a trusted certificate authority to enable SSL connectivity between the client application and the server.
```

### Feedback
* Correct Answer: C

***

## Q53
```
As part of implementing their disaster recovery plan, your company is trying to replicate their production MySQL database
 from their private data center to their GCP project using a Google Cloud VPN connection. 
They are experiencing latency issues and a small amount of packet loss that is disrupting the replication.
What should they do? 

A. Configure their replication to use UDP.
B. Configure a Google Cloud Dedicated Interconnect.
C. Restore their database daily using Google Cloud SQL.
D. Add additional VPN connections and load balance them.
E. Send the replicated transaction to Google Cloud Pub/Sub.
```

### Feedback
* Correct Answer: B

***

## Q54
```
Your customer support tool logs all email and chat conversations to Cloud Bigtable for retention and analysis. 
What is the recommended approach for sanitizing this data of personally identifiable information or payment card information before initial storage?

A. Hash all data using SHA256
B. Encrypt all data using elliptic curve cryptography
C. De-identify the data with the Cloud Data Loss Prevention API
D. Use regular expressions to find and redact phone numbers, email addresses, and credit card numbers
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/solutions/pci-dss-compliance-in-gcp#using_data_loss_prevention_api_to_sanitize_data

***

## Q55
```
You are using Cloud Shell and need to install a custom utility for use in a few weeks. 
Where can you store the file so it is in the default execution path and persists across sessions?

A. ~/bin
B. Cloud Storage
C. /google/scripts
D. /usr/local/bin
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/shell/docs/how-cloud-shell-works
* https://cloud.google.com/shell/docs/configuring-cloud-shell#environment_customization_script

***

## Q56
```
You want to create a private connection between your instances on Compute Engine and your on-premises data center. 
You require a connection of at least 20 Gbps. 
You want to follow Google-recommended practices. How should you set up the connection?

A. Create a VPC and connect it to your on-premises data center using Dedicated Interconnect.
B. Create a VPC and connect it to your on-premises data center using a single Cloud VPN.
C. Create a Cloud Content Delivery Network (Cloud CDN) and connect it to your on-premises data center using Dedicated Interconnect.
D. Create a Cloud Content Delivery Network (Cloud CDN) and connect it to your on-premises datacenter using a single Cloud VPN.
```

### Feedback
* Correct Answer: A


***

## Q57
```
You are analyzing and defining business processes to support your startup's trial usage of GCP, 
 and you don't yet know what consumer demand for your product will be. 
Your manager requires you to minimize GCP service costs and adhere to Google best practices. What should you do?

A. Utilize free tier and sustained use discounts. Provision a staff position for service cost management.
B. Utilize free tier and sustained use discounts. Provide training to the team about service cost management.
C. Utilize free tier and committed use discounts. Provision a staff position for service cost management.
D. Utilize free tier and committed use discounts. Provide training to the team about service cost management.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/docs/enterprise/best-practices-for-enterprise-organizations#billing_and_management

***

## Q58
```
You are building a continuous deployment pipeline for a project stored in a Git source repository
 and want to ensure that code changes can be verified before deploying to production. What should you do?

A. Use Spinnaker to deploy builds to production using the red/black deployment strategy so that changes can easily be rolled back.
B. Use Spinnaker to deploy builds to production and run tests on production deployments.
C. Use Jenkins to build the staging branches and the master branch. Build and deploy changes to production for 10% of users before doing a complete rollout.
D. Use Jenkins to monitor tags in the repository. Deploy staging tags to a staging environment for testing. After testing, tag the repository for production and deploy that to the production environment.
```

### Feedback
* Correct Answer: D

### References
* https://stackify.com/continuous-delivery-git-jenkins/
* https://github.com/GoogleCloudPlatform/continuous-deployment-on-kubernetes/blob/master/README.md
* https://cloud.google.com/solutions/continuous-delivery-spinnaker-kubernetes-engine

***

## Q59
```
You have an outage in your Compute Engine managed instance group: all instance keep restarting after 5 seconds. 
You have a health check configured, but autoscaling is disabled. 
Your colleague, who is a Linux expert, offered to look into the issue. 
You need to make sure that he can access the VMs. What should you do?

A. Grant your colleague the IAM role of project Viewer
B. Perform a rolling restart on the instance group
C. Disable the health check for the instance group. Add his SSH key to the project-wide SSH keys
D. Disable autoscaling for the instance group. Add his SSH key to the project-wide SSH Keys
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/compute/docs/access#granting_users_ssh_access_to_vm_instances
* https://cloud.google.com/compute/docs/access#accesscontrolusers
* https://cloud.google.com/compute/docs/instance-groups/autohealing-instances-in-migs

***

## Q60
```
Your company is migrating its on-premises data center into the cloud. 
As part of the migration, you want to integrate Kubernetes Engine for workload orchestration. 
Parts of your architecture must also be PCI DSS-compliant. Which of the following is most accurate?

A. App Engine is the only compute platform on GCP that is certified for PCI DSS hosting.
B. Kubernetes Engine cannot be used under PCI DSS because it is considered shared hosting.
C. Kubernetes Engine and GCP provide the tools you need to build a PCI DSS-compliant environment.
D. All Google Cloud services are usable because Google Cloud Platform is certified PCI-compliant.
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/solutions/pci-dss-and-gke-guide

***

## Q61
```
Your company has multiple on-premises systems that serve as sources for reporting. 
The data has not been maintained well and has become degraded over time.
You want to use Google-recommended practices to detect anomalies in your company data. What should you do?

A. Upload your files into Cloud Storage. Use Cloud Datalab to explore and clean your data.
B. Upload your files into Cloud Storage. Use Cloud Dataprep to explore and clean your data.
C. Connect Cloud Datalab to your on-premises systems. Use Cloud Datalab to explore and clean your data.
D. Connect Cloud Dataprep to your on-premises systems. Use Cloud Dataprep to explore and clean your data.
```

### Feedback
* Correct Answer: B


***

## Q62
```
Google Cloud Platform resources are managed hierarchically using organization, folders, and projects. 
When Cloud Identity and Access Management (IAM) policies exist at these different levels,
 what is the effective policy at a particular node of the hierarchy?

A. The effective policy is determined only by the policy set at the node
B. The effective policy is the policy set at the node and restricted by the policies of its ancestors
C. The effective policy is the union of the policy set at the node and policies inherited from its ancestors
D. The effective policy is the intersection of the policy set at the node and policies inherited from its ancestors
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy

***

## Q63
```
You are migrating your on-premises solution to Google Cloud in several phases. 
You will use Cloud VPN to maintain a connection between your on-premises systems and Google Cloud until the migration is completed. 
You want to make sure all your on-premise systems remain reachable during this period. 
How should you organize your networking in Google Cloud?

A. Use the same IP range on Google Cloud as you use on-premises
B. Use the same IP range on Google Cloud as you use on-premises for your primary IP range and use a secondary range that does not overlap with the range you use on-premises
C. Use an IP range on Google Cloud that does not overlap with the range you use on-premises
D. Use an IP range on Google Cloud that does not overlap with the range you use on-premises for your primary IP range and use a secondary range with the same IP range as you use on-premises
```

### Feedback
* Correct Answer: C
* Compare: D
  * Primary and secondary ranges for subnets cannot overlap with any allocated range, any primary or secondary range of another subnet in the same network, or any IP ranges of subnets in peered networks. Once we create a VPN, they all are part of the same network.
  * Primary and secondary ranges can't conflict with on-premises IP ranges if you have connected your VPC network to another network with Cloud VPN, Dedicated Interconnect, or Partner Interconnect.
### References
* https://cloud.google.com/vpc/docs/using-vpc
* https://cloud.google.com/vpc/docs/alias-ip#key_benefits_of_alias_ip_ranges

***

## Q64
```
You have found an error in your App Engine application caused by missing Cloud Datastore indexes. 
You have created a YAML file with the required indexes and want to deploy these new indexes to Cloud Datastore. 
What should you do? 

A. Point gcloud datastore create-indexes to your configuration file
B. Upload the configuration file the App Engine's default Cloud Storage bucket, and have App Engine detect the new indexes
C. In the GCP Console, use Datastore Admin to delete the current indexes and upload the new configuration file
D. Create an HTTP request to the built-in python module to send the index configuration file to your application
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/appengine/docs/standard/python/config/indexconfig#updating_indexes
* https://cloud.google.com/datastore/docs/tools/indexconfig
```
gcloud datastore indexes create index.yaml
```

***

## Q65
```
You have an application that will run on Compute Engine. 
You need to design an architecture that takes into account a disaster recovery plan
 that requires your application to fail over to another region in case of a regional outage. 
What should you do?

A. Deploy the application on two Compute Engine instances in the same project but in a different region. Use the first instance to serve traffic, and use the HTTP load balancing service to fail over to the standby instance in case of a disaster.
B. Deploy the application on a Compute Engine instance. Use the instance to serve traffic, and use the HTTP load balancing service to fail over to an instance on your premises in case of a disaster.
C. Deploy the application on two Compute Engine instance groups, each in the same project but in a different region. Use the first instance group to serve traffic, and use the HTTP load balancing service to fail over to the standby instance group in case of a disaster.
D. Deploy the application on two Compute Engine instance groups, each in separate project and a different region. Use the first instance group to serve traffic, and use the HTTP load balancing service to fail over to the standby instance in case of a disaster.
```

### Feedback
* Correct Answer: C


***

## Q66
```
You are deploying an application on App Engine that needs to integrate with an on-premises database. 
For security purposes, your on-premises database must not be accessible through the public Internet. 
What should you do?

A. Deploy your application on App Engine standard environment and use App Engine firewall rules to limit access to the open on-premises database.
B. Deploy your application on App Engine standard environment and use Cloud VPN to limit access to the on-premises database.
C. Deploy your application on App Engine flexible environment and use App Engine firewall rules to limit access to the on-premises database.
D. Deploy your application on App Engine flexible environment and use Cloud VPN to limit access to the on-premises database.
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/appengine/docs/flexible/python/using-third-party-databases#on_premises
* https://cloud.google.com/appengine/docs/the-appengine-environments
* https://cloud.google.com/appengine/docs/flexible/go/flexible-for-standard-users
* https://cloud.google.com/appengine/docs/flexible/python/using-third-party-databases
  * On premises: If you have existing on-premises databases that you want to make accessible to your App Engine app, you can either configure your internal network and firewall to give the database a public IP address or connect using a VPN.
  * Setting up Cloud VPN allows your App Engine app to access your on-premises network without directly exposing the database server to the public internet. Because App Engine and Compute Engine use the same networking infrastructure, you can use the VPN connection to establish a connection between the App Engine app and your on-premises database using the database server's internal IP address.

***

## Q67
```
You are working in a highly secured environment where public Internet access from the Compute Engine VMs is not allowed. 
You do not yet have a VPN connection to access an on-premises file server. 
You need to install specific software on a Compute Engine instance. 
How should you install the software?

A. Upload the required installation files to Cloud Storage. Configure the VM on a subnet with a Private Google Access subnet. Assign only an internal IP address to the VM. Download the installation files to the VM using gsutil.
B. Upload the required installation files to Cloud Storage and use firewall rules to block all traffic except the IP address range for Cloud Storage. Download the files to the VM using gsutil.
C. Upload the required installation files to Cloud Source Repositories. Configure the VM on a subnet with a Private Google Access subnet. Assign only an internal IP address to the VM. Download the installation files to the VM using gcloud.
D. Upload the required installation files to Cloud Source Repositories and use firewall rules to block all traffic except the IP address range for Cloud Source Repositories. Download the files to the VM using gsutil.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/vpc/docs/private-access-options#pga-supported
* https://cloud.google.com/vpc/docs/configure-private-google-access
  * You can allow these VMs to connect to the set of external IP addresses used by Google APIs and services by enabling Private Google Access on the subnet used by the VM's network interface.

***

## Q68
```
Your company is moving 75 TB of data into Google Cloud. 
You want to use Cloud Storage and follow Google-recommended practices. 
What should you do?

A. Move your data onto a Transfer Appliance. Use a Transfer Appliance Rehydrator to decrypt the data into Cloud Storage.
B. Move your data onto a Transfer Appliance. Use Cloud Dataprep to decrypt the data into Cloud Storage.
C. Install gsutil on each server that contains data. Use resumable transfers to upload the data into Cloud Storage.
D. Install gsutil on each server containing data. Use streaming transfers to upload the data into Cloud Storage.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/solutions/transferring-big-data-sets-to-gcp
* https://cloud.google.com/transfer-appliance/docs/2.0/overview
  * https://cloud.google.com/transfer-appliance/docs/2.0/data-rehydration
* https://cloud.google.com/storage-transfer/docs/overview
* https://cloud.google.com/solutions/migration-to-google-cloud-transferring-your-large-datasets
  * The expected turnaround time for a network appliance to be shipped, loaded with your data, shipped back, and rehydrated on Google Cloud is 50 days. If your online transfer timeframe is calculated to be substantially more than this timeframe, consider Transfer Appliance.
* https://cloud.google.com/solutions/images/big-data-transfer-how-to-get-started-transfer-size-and-speed.png
* Transfer Appliance is a good fit for your data transfer needs if:
  * You are an existing Google Cloud Platform (GCP) customer.
  * Your data size is greater than or equal to 10TB.
  * Your data resides in locations that Transfer Appliance is available.
  * It would take more than one week to upload your data.

***

## Q69
```
You have an application deployed on Kubernetes Engine using a Deployment named echo-deployment.
The deployment is exposed using a Service called echo-service. 
You need to perform an update to the application with minimal downtime to the application. What should you do?

A. Use kubectl set image deployment/echo-deployment <new-image>
B. Use the rolling update functionality of the Instance Group behind the Kubernetes cluster
C. Update the deployment yaml file with the new container image. Use kubectl delete deployment/echo-deployment and kubectl create -f <yaml-file>
D. Update the service yaml file which the new container image. Use kubectl delete service/echo-service and kubectl create -f <yaml-file>
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/kubernetes-engine/docs/how-to/updating-apps

***

## Q70
```
Your company is using BigQuery as its enterprise data warehouse. 
Data is distributed over several Google Cloud projects. 
All queries on BigQuery need to be billed on a single project. 
You want to make sure that no query costs are incurred on the projects that contain the data. 
Users should be able to query the datasets, but not edit them.
How should you configure users' access roles?

A. Add all users to a group. Grant the group the role of BigQuery user on the billing project and BigQuery dataViewer on the projects that contain the data.
B. Add all users to a group. Grant the group the roles of BigQuery dataViewer on the billing project and BigQuery user on the projects that contain the data.
C. Add all users to a group. Grant the group the roles of BigQuery jobUser on the billing project and BigQuery dataViewer on the projects that contain the data.
D. Add all users to a group. Grant the group the roles of BigQuery dataViewer on the billing project and BigQuery jobUser on the projects that contain the data.
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/bigquery/docs/access-control
* https://cloud.google.com/bigquery/docs/share-access-views
* https://cloud.google.com/bigquery/docs/access-control-examples#read_access_to_data_in_a_different_project
  * No query costs are incurred on the projects that contain the data – So DataViewer on the project that contain the data. 
  * bigquery.user is having permission to bigquery.datasets.create, here requirement is to query dataset. So bigquery.jobuser is more restrictive. 

***

## Q71
```
You have developed an application using Cloud ML Engine that recognizes famous paintings from uploaded images. 
You want to test the application and allow specific people to upload images for the next 24 hours. 
Not all users have a Google Account. How should you have users upload images?

A. Have users upload the images to Cloud Storage. Protect the bucket with a password that expires after 24 hours.
B. Have users upload the images to Cloud Storage using a signed URL that expires after 24 hours.
C. Create an App Engine web application where users can upload images. Configure App Engine to disable the application after 24 hours. Authenticate users via Cloud Identity.
D. Create an App Engine web application where users can upload images for the next 24 hours. Authenticate users via Cloud Identity.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/blog/products/storage-data-transfer/uploading-images-directly-to-cloud-storage-by-using-signed-url
  * Use signed URLs to give time-limited read or write access to an object through a URL you generate. Anyone with whom you share the URL can access the object for the duration of time you specify, regardless of whether or not they have a Google account.

***

## Q72
```
Your web application must comply with the requirements of the European Union's General Data Protection Regulation (GDPR). 
You are responsible for the technical architecture of your web application. What should you do?

A. Ensure that your web application only uses native features and services of Google Cloud Platform, because Google already has various certifications and provides "pass-on" compliance when you use native features.
B. Enable the relevant GDPR compliance setting within the GCPConsole for each of the services in use within your application.
C. Ensure that Cloud Security Scanner is part of your test planning strategy in order to pick up any compliance gaps.
D. Define a design for the security of data in your web application that meets GDPR requirements.
```

### Feedback
* Correct Answer: D

### References
* https://www.mobiloud.com/blog/gdpr-compliant-mobile-app/

***

## Q73
```
You need to set up Microsoft SQL Server on GCP. 
Management requires that there's no downtime in case of a data center outage in any of the zones within a GCP region. 
What should you do?

A. Configure a Cloud SQL instance with high availability enabled.
B. Configure a Cloud Spanner instance with a regional instance configuration.
C. Set up SQL Server on Compute Engine, using Always On Availability Groups using Windows Failover Clustering. Place nodes in different subnets.
D. Set up SQL Server Always On Availability Groups using Windows Failover Clustering. Place nodes in different zones.
```

### Feedback
* Correct Answer: D
* Compare: C

### References
* https://cloud.google.com/solutions/sql-server-always-on-compute-engine
* https://cloud.google.com/solutions/disaster-recovery-for-microsoft-sql-server
  * Failover cluster nodes can be set up in different Google Cloud zones. This architecture not only provides high availability on node failure, but also for zone failures. An example deployment of this strategy is discussed in the DR deployment alternatives section.
* https://cloud.google.com/compute/docs/instances/sql-server/configure-failover-cluster-instance
* https://cloud.google.com/sql/docs/sqlserver/high-availability
  * In the event of an instance or zone failure, this configuration reduces downtime, and your data continues to be available to client applications
* https://cloud.google.com/sql/docs/sqlserver/configure-ha
* https://cloud.google.com/compute/docs/instances/sql-server/configure-availability
  * If you run multiple SQL Server Enterprise instances on Compute Engine, you can configure those instances to use Windows Server Failover Clustering and SQL Server AlwaysOn Availability Groups to support high availability and disaster recovery.
* Different zones vs. different subnets
  * Different zones + different subnets + multiple subnets:
    * https://cloud.google.com/solutions/deploy-multi-subnet-sql-server
  * Same zones + different subnets + multiple subnets:
    * https://cloud.google.com/compute/docs/instances/sql-server/configure-availability

***

## Q74
```
The development team has provided you with a Kubernetes Deployment file. 
You have no infrastructure yet and need to deploy the application. What should you do?

A. Use gcloud to create a Kubernetes cluster. Use Deployment Manager to create the deployment.
B. Use gcloud to create a Kubernetes cluster. Use kubectl to create the deployment.
C. Use kubectl to create a Kubernetes cluster. Use Deployment Manager to create the deployment.
D. Use kubectl to create a Kubernetes cluster. Use kubectl to create the deployment.
```

### Feedback
* Correct Answer: B

***

## Q75
```
You need to evaluate your team readiness for a new GCP project. 
You must perform the evaluation and create a skills gap plan incorporates the business goal of cost optimization. 
Your team has deployed two GCP projects successfully to date. What should you do? 

A. Allocate budget for team training. Set a deadline for the new GCP project. 
B. Allocate budget for team training. Create a roadmap for your team to achieve Google Cloud certification based on job role. 
C. Allocate budget to hire skilled external consultants. Set a deadline for the new GCP project. 
D. Allocate budget to hire skilled external consultants. Create a roadmap for your team to achieve Google Cloud certification based on job role. 
```

### Feedback
* Correct Answer: A

***

## Q76
```
You are designing an application for use only during business hours. 
For the minimum viable product release, you'd like to use a managed product that automatically "scales to zero"
 so you don't incur costs when there is no activity. 
Which primary compute resource should you choose?

A. Cloud Functions
B. Compute Engine
C. Kubernetes Engine
D. AppEngine flexible environment
```

### Feedback
* Correct Answer: A
  * A) Cloud Function - Event driven and can scale down to zero.
  * B) Compute Engine - Will cost you something to keep it up and running, even preemptible VMs will cost.
  * C) Kubernetes - It can scale down to zero but will not be free and it take time to spin-up.
  * D) App Engine Flexible - Minimum 1 instance is needed as compared to App Engine Standard (Zero to planet) hence there will be some cost all the time.

### References
* https://cloud.google.com/serverless-options
  * App Engine standard environment, Cloud Functions & Cloud Run can scale to zero

***

## Q77
```
You are creating an App Engine application that uses Cloud Datastore as its persistence layer. 
You need to retrieve several root entities for which you have the identifiers. 
You want to minimize the overhead in operations performed by Cloud Datastore. What should you do?

A. Create the Key object for each Entity and run a batch get operation
B. Create the Key object for each Entity and run multiple get operations, one operation for each entity
C. Use the identifiers to create a query filter and run a batch query operation
D. Use the identifiers to create a query filter and run multiple query operations, one operation for each entity
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/datastore/docs/concepts/entities#batch_operations
* https://cloud.google.com/datastore/docs/best-practices
  * Use batch operations for your reads, writes, and deletes instead of single operations. Batch operations are more efficient because they perform multiple operations with the same overhead as a single operation.
  * Firestore in Datastore mode supports batch versions of the operations which allow it to operate on multiple objects in a single Datastore mode call.
Such batch calls are faster than making separate calls for each individual entity because they incur the overhead for only one service call. If multiple entity groups are involved, the work for all the groups is performed in parallel on the server side.
* https://cloud.google.com/datastore/docs/concepts/entities#datastore-datastore-named-key-python
  * Each entity in a Datastore mode database has a key that uniquely identifies it. The key consists of the following components:
```
• The namespace of the entity, which allows for multitenancy
• The kind of the entity, which categorizes it for the purpose of queries
• An identifier for the individual entity, which can be either
• a key name string
• an integer numeric ID
• An optional ancestor path locating the entity within the database hierarchy
An application can fetch an individual entity from the database using the entity's key,
 or it can retrieve one or more entities by issuing a query based on the entities' keys or property values.
```

***

## Q78
```
You need to upload files from your on-premises environment to Cloud Storage. 
You want the files to be encrypted on Cloud Storage using customer-supplied encryption keys. What should you do?

A. Supply the encryption key in a .boto configuration file. Use gsutil to upload the files. 
B. Supply the encryption key using gcloud config. Use gsutil to upload the files to that bucket. 
C. Use gsutil to upload the files, and use the flag --encryption-key to supply the encryption key. 
D. Use gsutil to create a bucket, and use the flag --encryption-key to supply the encryption key. Use gsutil to upload the files to that bucket.
```

### Feedback
* Correct Answer: A
* D is wrong because gsutil kms --encryption-key is for CMEK (customer managed encryption key) using cloud kms, not for CSEK (customer supplied encryption key).
  * Note that if you'd like to specify CMEKs on a per-command basis without needing to edit your boto file, you may specify the key name as top-level boto option: gsutil -o 'GSUtil:encryption_key=projects/PROJECT_ID/locations/LOCATION/keyRings/KEYRING/cryptoKeys/KEYNAME' \
cp /some/local/file gs://my-bucket/

### References
* https://cloud.google.com/storage/docs/encryption/customer-supplied-keys#gsutil
* https://cloud.google.com/storage/docs/gsutil/addlhelp/UsingEncryptionKeys#generating-customer-supplied-encryption-keys
* https://cloud.google.com/storage/docs/encryption
  * https://cloud.google.com/storage/docs/encryption/customer-supplied-keys
  * https://cloud.google.com/storage/docs/encryption/customer-managed-keys

***

## Q79
```
Your customer wants to capture multiple GBs of aggregate real-time key performance indicators (KPIs)
 from their game servers running on Google Cloud Platform and monitor the KPIs with low latency. 
How should they capture the KPIs?

A. Store time-series data from the game servers in Google Bigtable, and view it using Google Data Studio.
B. Output custom metrics to Stackdriver from the game servers, and create a Dashboard in Stackdriver Monitoring Console to view them.
C. Schedule BigQuery load jobs to ingest analytics files uploaded to Cloud Storage every ten minutes, and visualize the results in Google Data Studio.
D. Insert the KPIs into Cloud Datastore entities, and run ad hoc analysis and visualizations of them in Cloud Datalab.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/solutions/data-lifecycle-cloud-platform
* https://cloud.google.com/monitoring/api/v3/metrics-details#metric-kinds
* https://cloud.google.com/monitoring/api/v3/latency-n-retention#latency
* https://cloud.google.com/monitoring/custom-metrics
* https://cloud.google.com/monitoring/dashboards
* https://datastudio.google.com/data

***

## Q80
```
You have a Python web application with many dependencies that requires 0.1 CPU cores and 128 MB of memory to operate in production. 
You want to monitor and maximize machine utilization. 
You also want to reliably deploy new versions of the application. Which set of steps should you take?

A. Perform the following: 1. Create a managed instance group with f1-micro type machines. 2. Use a startup script to clone the repository, check out the production branch, install the dependencies, and start the Python app. 3. Restart the instances to automatically deploy new production releases.
B. Perform the following: 1. Create a managed instance group with n1-standard-1 type machines. 2. Build a Compute Engine image from the production branch that contains all of the dependencies and automatically starts the Python app. 3. Rebuild the Compute Engine image, and update the instance template to deploy new production releases.
C. Perform the following: 1. Create a Kubernetes Engine cluster with n1-standard-1 type machines. 2. Build a Docker image from the production branch with all of the dependencies, and tag it with the version number. 3. Create a Kubernetes Deployment with the imagePullPolicy set to "IfNotPresent" in the staging namespace, and then promote it to the production namespace after testing.
D. Perform the following: 1. Create a GKE cluster with n1-standard-4 type machines. 2. Build a Docker image from the master branch with all of the dependencies, and tag it with "latest". 3. Create a Kubernetes Deployment in the default namespace with the imagePullPolicy set to "Always". Restart the pods to automatically deploy new production releases.
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/compute/docs/machine-types
* https://cloud.google.com/compute/docs/containers/deploying-containers
  * Running each microservice on a separate virtual machine (VM) on Compute Engine could make the operating system overhead a significant part of your cost. Google Kubernetes Engine lets you deploy multiple containers and groups of containers for each VM instance, which can allocate host VM resources more efficiently to microservices with a smaller footprint.
* https://cloud.google.com/compute/docs/instance-templates

***

## Q81
```
Your company wants to start using Google Cloud resources
 but wants to retain their on-premises Active Directory domain controller for identity management.
What should you do?

A. Use the Admin Directory API to authenticate against the Active Directory domain controller.
B. Use Google Cloud Directory Sync to synchronize Active Directory usernames with cloud identities and configure SAML SSO.
C. Use Cloud Identity-Aware Proxy configured to use the on-premises Active Directory domain controller as an identity provider.
D. Use Compute Engine to create an Active Directory (AD) domain controller that is a replica of the on-premises AD domain controller using Google Cloud Directory Sync.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/iap/docs/concepts-overview
* https://cloud.google.com/solutions/federating-gcp-with-active-directory-introduction
* https://cloud.google.com/blog/products/identity-security/using-your-existing-identity-management-system-with-google-cloud-platform
* https://cloud.google.com/iap/docs/concepts-overview#authentication
* https://cloud.google.com/solutions/policies/designing-gcp-policies-enterprise

***

## Q82
```
You are running a cluster on Kubernetes Engine (GKE) to serve a web application. 
Users are reporting that a specific part of the application is not responding anymore. 
You notice that all pods of your deployment keep restarting after 2 seconds. 
The application writes logs to standard output. You want to inspect the logs to find the cause of the issue. 
Which approach can you take?

A. Review the Stackdriver logs for each Compute Engine instance that is serving as a node in the cluster.
B. Review the Stackdriver logs for the specific GKE container that is serving the unresponsive part of the application.
C. Connect to the cluster using gcloud credentials and connect to a container in one of the pods to read the logs.
D. Review the Serial Port logs for each Compute Engine instance that is serving as a node in the cluster.
```

### Feedback
* Correct Answer: B


***

## Q83
```
You are using a single Cloud SQL instance to serve your application from a specific zone. 
You want to introduce high availability. What should you do? 

A. Create a read replica instance in a different region
B. Create a failover replica instance in a different region
C. Create a read replica instance in the same region, but in a different zone
D. Create a failover replica instance in the same region, but in a different zone
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/sql/docs/mysql/high-availability#failover

***

## Q84
```
Your company is running a stateless application on a Compute Engine instance. 
The application is used heavily during regular business hours and lightly outside of business hours. 
Users are reporting that the application is slow during peak hours. 
You need to optimize the application's performance. What should you do?

A. Create a snapshot of the existing disk. Create an instance template from the snapshot. Create an autoscaled managed instance group from the instance template.
B. Create a snapshot of the existing disk. Create a custom image from the snapshot. Create an autoscaled managed instance group from the custom image.
C. Create a custom image from the existing disk. Create an instance template from the custom image. Create an autoscaled managed instance group from the instance template.
D. Create an instance template from the existing disk. Create a custom image from the instance template. Create an autoscaled managed instance group from the custom image.
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/compute/docs/instance-templates/create-instance-templates#using_custom_or_public_images_in_your_instance_templates

***

## Q85
```
Your web application has several VM instances running within a VPC. 
You want to restrict communications between instances to only the paths and ports you authorize,
 but you don't want to rely on static IP addresses or subnets because the app can autoscale. 
How should you restrict communications?

A. Use separate VPCs to restrict traffic
B. Use firewall rules based on network tags attached to the compute instances
C. Use Cloud DNS and only allow connections from authorized hostnames
D. Use service accounts and configure the web application particular service accounts to have access
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/vpc/docs/using-vpc
* https://cloud.google.com/vpc/docs/routes
* https://cloud.google.com/vpc/docs/add-remove-network-tags

***

## Q86
```
You are using Cloud SQL as the database backend for a large CRM deployment. 
You want to scale as usage increases and ensure that you don't run out of storage,
 maintain 75% CPU usage cores, and keep replication lag below 60 seconds. 
What are the correct steps to meet your requirements?

A. 1. Enable automatic storage increase for the instance. 2. Create a Stackdriver alert when CPU usage exceeds 75%, and change the instance type to reduce CPU usage. 3. Create a Stackdriver alert for replication lag, and shard the database to reduce replication time.
B. 1. Enable automatic storage increase for the instance. 2. Change the instance type to a 32-core machine type to keep CPU usage below 75%. 3. Create a Stackdriver alert for replication lag, and deploy memcache to reduce load on the master.
C. 1. Create a Stackdriver alert when storage exceeds 75%, and increase the available storage on the instance to create more space. 2. Deploy memcached to reduce CPU load. 3. Change the instance type to a 32-core machine type to reduce replication lag.
D. 1. Create a Stackdriver alert when storage exceeds 75%, and increase the available storage on the instance to create more space. 2. Deploy memcached to reduce CPU load. 3. Create a Stackdriver alert for replication lag, and change the instance type to a 32-core machine type to reduce replication lag.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/sql/docs/mysql/high-availability#replication-lag

***

## Q87
```
You are tasked with building an online analytical processing (OLAP) marketing analytics and reporting tool. 
This requires a relational database that can operate on hundreds of terabytes of data. 
What is the Google-recommended tool for such applications?

A. Cloud Spanner, because it is globally distributed
B. Cloud SQL, because it is a fully managed relational database
C. Cloud Firestore, because it offers real-time synchronization across devices
D. BigQuery, because it is designed for large-scale processing of tabular data
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/files/BigQueryTechnicalWP.pdf

***

## Q88
```
You have deployed an application to Kubernetes Engine,
 and are using the Cloud SQL proxy container to make the Cloud SQL database available to the services running on Kubernetes. 
You are notified that the application is reporting database connection issues. 
Your company policies require a post-mortem. What should you do? 

A. Use gcloud sql instances restart.
B. Validate that the Service Account used by the Cloud SQL proxy container still has the **Cloud SQL Editor** role.
C. In the GCP Console, navigate to Stackdriver Logging. Consult logs for Kubernetes Engine and Cloud SQL.
D. In the GCP Console, navigate to Cloud SQL. Restore the latest backup. Use kubectl to restart all pods.
```

### Feedback
* Correct Answer: B
* Compare: C

### References
* https://cloud.google.com/sql/docs/mysql/connect-kubernetes-engine#providing_the_service_account_to_the_proxy
* https://cloud.google.com/sql/docs/mysql/sql-proxy#troubleshooting
  * https://cloud.google.com/sql/docs/mysql/sql-proxy#authentication-options

***

## Q89
```
Your company pushes batches of sensitive transaction data from its application server VMs to Cloud Pub/Sub for processing and storage. 
What is the Google-recommended way for your application to authenticate to the required Google Cloud services?
 
A. Ensure that VM service accounts are granted the appropriate Cloud Pub/Sub IAM roles. 
B. Ensure that VM service accounts do not have access to Cloud Pub/Sub, and use VM access scopes to grant the appropriate Cloud Pub/Sub IAM roles.
C. Generate an OAuth2 access token for accessing Cloud Pub/Sub, encrypt it, and store it in Cloud Storage for access from each VM.
D. Create a gateway to Cloud Pub/Sub using a Cloud Function, and grant the Cloud Function service account the appropriate Cloud Pub/Sub IAM roles.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/compute/docs/access/create-enable-service-accounts-for-instances
  * The service account can only execute API methods that are allowed by both the access scope and the service account's specific IAM roles.

***

## Q90
```
You want to establish a Compute Engine application in a single VPC across two regions. 
The application must communicate over VPN to an on-premises network.
How should you deploy the VPN?
 
A. Use VPC Network Peering between the VPC and the on-premises network.
B. Expose the VPC to the on-premises network using IAM and VPC Sharing.
C. Create a global Cloud VPN Gateway with VPN tunnels from each region to the on-premises peer gateway.
D. Deploy Cloud VPN Gateway in each region. Ensure that each region has at least one VPN tunnel to the on-premises peer gateway.
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/vpn/docs/how-to/creating-static-vpns
* https://cloud.google.com/vpc/docs/vpc-peering
* https://cloud.google.com/vpn/docs/how-to/creating-vpn-dynamic-routes
  * "Region — Cloud VPN gateways and tunnels are regional objects. Choose a Google Cloud region where the gateway will be located. Instances and other resources in different regions can use the tunnel for egress traffic subject to the order of routes. For best performance, locate the gateway and tunnel in the same region as relevant Google Cloud resources."
* https://cloud.google.com/network-connectivity/docs/vpn/how-to/creating-static-vpns#creating_a_gateway_and_tunnel

***

## Q91
```
Your applications will be writing their logs to BigQuery for analysis. 
Each application should have its own table. Any logs older than 45 days should be removed.
You want to optimize storage and follow Google-recommended practices. What should you do?

A. Configure the expiration time for your tables at 45 days
B. Make the tables time-partitioned, and configure the partition expiration at 45 days
C. Rely on BigQuery's default behavior to prune application logs older than 45 days
D. Create a script that uses the BigQuery command line tool (bq) to remove records older than 45 days
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/bigquery/docs/managing-tables
* https://cloud.google.com/bigquery/docs/best-practices-storage
  * Best practice: Configure the default table expiration for your datasets, configure the expiration time for your tables, and configure the partition expiration for partitioned tables.
* https://cloud.google.com/bigquery/docs/managing-partitioned-tables


***

## Q92
```
You want your Google Kubernetes Engine cluster to automatically add or remove nodes based on CPUload.
What should you do?

A. Configure a HorizontalPodAutoscaler with a target CPU usage. Enable the Cluster Autoscaler from the GCP Console.
B. Configure a HorizontalPodAutoscaler with a target CPU usage. Enable autoscaling on the managed instance group for the cluster using the gcloud command.
C. Create a deployment and set the maxUnavailable and maxSurge properties. Enable the Cluster Autoscaler using the gcloud command.
D. Create a deployment and set the maxUnavailable and maxSurge properties. Enable autoscaling on the cluster managed instance group from the GCP Console.
```

### Feedback
* Correct Answer: A

***

## Q93
```
You need to develop procedures to verify resilience of disaster recovery for remote recovery using GCP. 
Your production environment is hosted on-premises. 
You need to establish a secure, redundant connection between your on-premises network and the GCP network. 
What should you do? 

A. Verify that Dedicated Interconnect can replicate files to GCP. Verify that direct peering can establish a secure connection between your networks if Dedicated Interconnect fails.
B. Verify that Dedicated Interconnect can replicate files to GCP. Verify that Cloud VPN can establish a secure connection between your networks if Dedicated Interconnect fails.
C. Verify that the Transfer Appliance can replicate files to GCP. Verify that direct peering can establish a secure connection between your networks if the Transfer Appliance fails.
D. Verify that the Transfer Appliance can replicate files to GCP. Verify that Cloud VPN can establish a secure connection between your networks if the Transfer Appliance fails.
```

### Feedback
* Correct Answer: B
* Keywords, Resilience=VPN, Remote=Interconnect

### References
* https://cloud.google.com/network-connectivity/docs/how-to/choose-product#dp-compare
* https://cloud.google.com/interconnect/docs/how-to/direct-peering
* https://cloud.google.com/network-connectivity/docs/direct-peering
* https://cloud.google.com/transfer-appliance/docs/4.0/overview

***

## Q94
```
Your company operates nationally and plans to use GCP for multiple batch workloads, including some that are not time-critical. 
You also need to use GCP services that are HIPAA-certified and manage service costs.
How should you design to meet Google best practices?

A. Provisioning preemptible VMs to reduce cost. Discontinue use of all GCP services and APIs that are not HIPAA-compliant.
B. Provisioning preemptible VMs to reduce cost. Disable and then discontinue use of all GCP and APIs that are not HIPAA-compliant.
C. Provision standard VMs in the same region to reduce cost. Discontinue use of all GCP services and APIs that are not HIPAA-compliant.
D. Provision standard VMs to the same region to reduce cost. Disable and then discontinue use of all GCP services and APIs that are not HIPAA-compliant.
```

### Feedback
* Correct Answer: B

### References
* Key word: not time-critical
* https://cloud.google.com/security/compliance/hipaa/
* https://cloud.google.com/preemptible-vms

***

## Q95
```
Your customer wants to do resilience testing of their authentication layer. 
This consists of a regional managed instance group serving a public REST API that reads from and writes to a Cloud SQL instance.
What should you do?

A. Engage with a security company to run web scrapers that look your users' authentication data on malicious websites and notify you if any if found.
B. Deploy intrusion detection software to your virtual machines to detect and log unauthorized access.
C. Schedule a disaster simulation exercise during which you can shut off all VMs in a zone to see how your application behaves.
D. Configure a read replica for your Cloud SQL instance in a different zone than the master, and then manually trigger a failover while monitoring KPIs for our REST API.
```

### Feedback
* Correct Answer: C
* A & B are security assessment and D is changing architecture (you are testing another configuration, not your production configuration)

### References
* https://cloud.google.com/solutions/scalable-and-resilient-apps
  * A well-designed application should scale seamlessly as demand increases and decreases, and be resilient enough to withstand the loss of one or more compute resources.
 * Resilience: designed to withstand the unexpected
  * A highly-available, or resilient, application is one that continues to function despite expected or unexpected failures of components in the system. If a single instance fails or an entire zone experiences a problem, a resilient application remains fault tolerant—continuing to function and repairing itself automatically if necessary. Because stateful information isn’t stored on any single instance, the loss of an instance—or even an entire zone—should not impact the application’s performance.
* https://cloud.google.com/sql/docs/mysql/replication/create-replica

***

## Q96
```
Your BigQuery project has several users. 
For audit purposes, you need to see how many queries each user ran in the last month. 
What should you do?

A. Connect Google Data Studio to BigQuery. Create a dimension for the users and a metric for the amount of queries per user.
B. In the BigQuery interface, execute a query on the JOBS table to get the required information.
C. Use "˜bq show' to list all jobs. Per job, use "˜bq Is' to list job information and get the required information.
D. Use Cloud Audit Logging to view Cloud Audit Logs, and create a filter on the query operation to get the required information.
```

### Feedback
* Correct Answer: D
* Compare: B
* 1.-Cloud Audit Logs maintains audit logs for admin activity, data access and system events. BIGQUERY is automatically send to cloud audit log functionality.
* 2.- In the filter you can filter relevant BigQuery Audit messages, you can express filters as part of the export

### References
* https://cloud.google.com/bigquery/docs/access-control
* https://cloud.google.com/logging/docs/audit
* https://cloud.google.com/bigquery/docs/reference/auditlogs#ids
* https://cloud.google.com/bigquery/docs/reference/auditlogs#auditlog_examples
* https://cloud.google.com/bigquery/docs/reference/auditlogs#example_most_popular_datasets
* https://cloud.google.com/bigquery/docs/managing-jobs
* https://cloud.google.com/bigquery/docs/information-schema-jobs

***

## Q97
```
You want to automate the creation of a managed instance group. 
The VMs have many OS package dependencies. You want to minimize the startup time for VMs in the instance group.
What should you do?

A. Use Terraform to create the managed instance group and a startup script to install the OS package dependencies.
B. Create a custom VM image with all OS package dependencies. Use Deployment Manager to create the managed instance group with the VM image.
C. Use Puppet to create the managed instance group and install the OS package dependencies.
D. Use Deployment Manager to create the managed instance group and Ansible to install the OS package dependencies.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/compute/docs/instance-templates/create-instance-templates#using_custom_or_public_images_in_your_instance_templates
  * "Custom images are more deterministic and start more quickly than instances with startup scripts. However, startup scripts are more flexible and let you update the apps and settings in your instances more easily."

***

## Q98
```
Your company captures all web traffic data in Google Analytics 360 and stores it in BigQuery. 
Each country has its own dataset. Each dataset has multiple tables.
You want analysts from each country to be able to see and query only the data for their respective countries.
How should you configure the access rights?

A. Create a group per country. Add analysts to their respective country-groups. Create a single group "˜all_analysts', and add all country-groups as members. Grant the "˜all-analysts' group the IAM role of BigQuery jobUser. Share the appropriate dataset with view access with each respective analyst country-group.
B. Create a group per country. Add analysts to their respective country-groups. Create a single group "˜all_analysts', and add all country-groups as members. Grant the "˜all-analysts' group the IAM role of BigQuery jobUser. Share the appropriate tables with view access with each respective analyst country-group.
C. Create a group per country. Add analysts to their respective country-groups. Create a single group "˜all_analysts', and add all country-groups as members. Grant the "˜all-analysts' group the IAM role of BigQuery dataViewer. Share the appropriate dataset with view access with each respective analyst country-group.
D. Create a group per country. Add analysts to their respective country-groups. Create a single group "˜all_analysts', and add all country-groups as members. Grant the "˜all-analysts' group the IAM role of BigQuery dataViewer. Share the appropriate table with view access with each respective analyst country-group.
```

### Feedback
* Correct Answer: A
* jobUser role provides permissions to run jobs, including queries. However to run queries, one also needs read access to data.
  * sharing dataset with dataViewer permission (includes bigquery.tables.getData) to respective country group will allow only that group to read data
Therefore giving jobUser permission across all datasets but dataViewer permissions at country-specific dataset level satisfies the requirements of this question.
* JobUser Role-This is applied at the project level and give permission to run queries on projects
  * DataViewer Role- if it applied on the dataset and list the datasets, tables. If applied on the Project level then list all datasets at project level.

### References
* https://cloud.google.com/bigquery/docs/access-control
* https://cloud.google.com/bigquery/docs/access-control-examples
* https://cloud.google.com/bigquery/docs/jobs-overview

***

## Q99
```
You have been engaged by your client to lead the migration of their application infrastructure to GCP. 
One of their current problems is that the on-premises high performance SAN is requiring
 frequent and expensive upgrades to keep up with the variety of workloads that are identified as follows:
 20TB of log archives retained for legal reasons;
 500 GB of VM boot/data volumes and templates;
 500 GB of image thumbnails;
 200 GB of customer session state data that allows customers to restart sessions even if off-line for several days.
Which of the following best reflects your recommendations for a cost-effective storage allocation?

A. Local SSD for customer session state data. Lifecycle-managed Cloud Storage for log archives, thumbnails, and VM boot/data volumes.
B. Memcache backed by Cloud Datastore for the customer session state data. Lifecycle-managed Cloud Storage for log archives, thumbnails, and VM boot/data volumes.
C. Memcache backed by Cloud SQL for customer session state data. Assorted local SSD-backed instances for VM boot/data volumes. Cloud Storage for log archives and thumbnails.
D. Memcache backed by Persistent Disk SSD storage for customer session state data. Assorted local SSD-backed instances for VM boot/data volumes. Cloud Storage for log archives and thumbnails.
```

### Feedback
* Correct Answer: B
* we can eliminate A because the keyword is high performance memcache is require and we can also eliminate c and d bacause local-SSD disks are ephemeral. You don't really want to run your data disk on them 

### References
* https://cloud.google.com/compute/docs/disks/local-ssd#data_persistence
* https://cloud.google.com/local-ssd
* https://cloud.google.com/compute/docs/disks
  * Local SSDs cannot be used as boot devices

***

## Q100
```
Your web application uses Google Kubernetes Engine to manage several workloads. 
One workload requires a consistent set of hostnames even after pod scaling and relaunches.
Which feature of Kubernetes should you use to accomplish this?

A. StatefulSets
B. Role-based access control
C. Container environment variables
D. Persistent Volumes
```

### Feedback
* Correct Answer: A

### References
* https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/

***

## Q101
```
You are using Cloud CDN to deliver static HTTP(S) website content hosted on a Compute Engine instance group. 
You want to improve the cache hit ratio.
What should you do?

A. Customize the cache keys to omit the protocol from the key.
B. Shorten the expiration time of the cached objects.
C. Make sure the HTTP(S) header "Cache-Region" points to the closest region of your users.
D. Replicate the static content in a Cloud Storage bucket. Point CloudCDN toward a load balancer on that bucket.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/cdn/docs/best-practices#cache-hit-ratio
* https://cloud.google.com/cdn/docs/caching#cache-keys

***

## Q102
```
Your architecture calls for the centralized collection of all admin activity and VM system logs within your project.
How should you collect these logs from both VMs and services?

A. All admin and VM system logs are automatically collected by Stackdriver.
B. Stackdriver automatically collects admin activity logs for most services. The Stackdriver Logging agent must be installed on each instance to collect system logs.
C. Launch a custom syslogd compute instance and configure your GCP project and VMs to forward all logs to it.
D. Install the Stackdriver Logging agent on a single compute instance and let it collect all audit and access logs for your environment.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/logging/docs/agent/default-logs
  * Cloud Audit Logs includes three types of audit logs: Admin Activity, Data Access, and System Event.

***

## Q103
```
You have an App Engine application that needs to be updated. 
You want to test the update with production traffic before replacing the current application version. 
What should you do? 

A. Deploy the update using the Instance Group Updater to create a partial rollout, which allows for canary testing.
B. Deploy the update as a new version in the App Engine application, and split traffic between the new and current versions.
C. Deploy the update in a new VPC, and use Google's global HTTP load balancing to split traffic between the update and current applications.
D. Deploy the update as a new App Engine application, and use Google's global HTTP load balancing to split traffic between the new and current applications.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/appengine/docs/admin-api/deploying-apps
  * https://cloud.google.com/appengine/docs/admin-api/migrating-splitting-traffic


***

## Q104
```
All compute Engine instances in your VPC should be able to connect to an Active Directory server on specific ports. 
Any other traffic emerging from your instances is not allowed. 
You want to enforce this using VPC firewall rules.
How should you configure the firewall rules?

A. Create an egress rule with priority 1000 to deny all traffic for all instances. Create another egress rule with priority 100 to allow the Active Directory traffic for all instances.
B. Create an egress rule with priority 100 to deny all traffic for all instances. Create another egress rule with priority 1000 to allow the Active Directory traffic for all instances.
C. Create an egress rule with priority 1000 to allow the Active Directory traffic. Rely on the implied deny egress rule with priority 100 to block all traffic for all instances.
D. Create an egress rule with priority 100 to allow the Active Directory traffic. Rely on the implied deny egress rule with priority 1000 to block all traffic for all instances.
```

### Feedback
* Correct Answer: A
* by defining firewall rules with higher priority. Firewall rules have a priority specified by an integer from 0 to 65535, with 0 being the highest priority and 65535 being the lowest."

### References
* https://cloud.google.com/vpc/docs/firewalls#default_firewall_rules

***

## Q105
```
Your customer runs a web service used by e-commerce sites to offer product recommendations to users. 
The company has begun experimenting with a machine learning model on Google Cloud Platform to improve the quality of results.
What should the customer do to improve their model's results over time?

A. Export Cloud Machine Learning Engine performance metrics from Stackdriver to BigQuery, to be used to analyze the efficiency of the model.
B. Build a roadmap to move the machine learning model training from Cloud GPUs to Cloud TPUs, which offer better results.
C. Monitor Compute Engine announcements for availability of newer CPU architectures, and deploy the model to them as soon as they are available for additional performance.
D. Save a history of recommendations and results of the recommendations in BigQuery, to be used as training data.
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/solutions/building-a-serverless-ml-model

***

## Q106
```
A development team at your company has created a dockerized HTTPS web application. 
You need to deploy the application on Google Kubernetes Engine (GKE) and make sure that the application scales automatically.
How should you deploy to GKE?

A. Use the Horizontal Pod Autoscaler and enable cluster autoscaling. Use an Ingress resource to load-balance the HTTPS traffic.
B. Use the Horizontal Pod Autoscaler and enable cluster autoscaling on the Kubernetes cluster. Use a Service resource of type LoadBalancer to load-balance the HTTPS traffic.
C. Enable autoscaling on the Compute Engine instance group. Use an Ingress resource to load balance the HTTPS traffic.
D. Enable autoscaling on the Compute Engine instance group. Use a Service resource of type LoadBalancer to load-balance the HTTPS traffic.
```

### Feedback
* Correct Answer: A
* Compare: B

### References
* https://cloud.google.com/kubernetes-engine/docs/how-to/cluster-autoscaler
* https://cloud.google.com/kubernetes-engine/docs/tutorials/http-balancer
* https://cloud.google.com/kubernetes-engine/docs/concepts/ingress

***

## Q107
```
You need to design a solution for global load balancing based on the URL path being requested. 
You need to ensure operations reliability and end-to-end in-transit encryption based on Google best practices.
What should you do?

A. Create a cross-region load balancer with URL Maps.
B. Create an HTTPS load balancer with URL maps.
C. Create appropriate instance groups and instances. Configure SSL proxy load balancing.
D. Create a global forwarding rule. Configure SSL proxy balancing.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/load-balancing/docs/https/url-map

***

## Q108
```
You have an application that makes HTTP requests to Cloud Storage. 
Occasionally the requests fail with HTTP status codes of 5xx and 429.
How should you handle these types of errors?

A. Use gRPC instead of HTTP for better performance.
B. Implement retry logic using a truncated exponential backoff strategy. 
C. Make sure the Cloud Storage bucket is multi-regional for geo-redundancy. 
D. Monitor https://status.cloud.google.com/feed.atom and only make requests if Cloud Storage is not reporting an incident.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/storage/docs/json_api/v1/status-codes
* https://cloud.google.com/iot/docs/how-tos/exponential-backoff
  * Truncated exponential backoff is a standard error-handling strategy for network applications. In this approach, a client periodically retries a failed request with increasing delays between requests. Clients should use truncated exponential backoff for all requests to Cloud IoT Core that return HTTP 5xx and 429 response codes, a well as for disconnections from the MQTT server.


***

## Q109
```
You need to develop procedures to test a disaster plan for a mission-critical application. 
You want to use Google-recommended practices and native capabilities within GCP.
What should you do?

A. Use Deployment Manager to automate service provisioning. Use Activity Logs to monitor and debug your tests.
B. Use Deployment Manager to automate service provisioning. Use Stackdriver to monitor and debug your tests.
C. Use gcloud scripts to automate service provisioning. Use Activity Logs monitor and debug your tests.
D. Use gcloud scripts to automate service provisioning. Use Stackdriver to monitor and debug your tests.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/solutions/dr-scenarios-planning-guide

***

## Q110
```
Your company creates rendering software which users can download from the company website. 
Your company has customers all over the world. You want to minimize latency for all your customers. 
You want to follow Google-recommended practices.
How should you store the files?

A. Save the files in a Multi-Regional Cloud Storage bucket.
B. Save the files in a Regional Cloud Storage bucket, one bucket per zone of the region.
C. Save the files in multiple Regional Cloud Storage buckets, one bucket per zone per region.
D. Save the files in multiple Multi-Regional Cloud Storage buckets, one bucket per multi-region.
```

### Feedback
* Correct Answer: D
* Store your data in a region closest to your application's users. For instance, for EU data you might choose an EU bucket, and for US data you might choose a US bucket. For more information, see Bucket Locations.

### References
* https://cloud.google.com/storage/docs/locations
  * A good location balances latency, availability, and bandwidth costs for data consumers. Use a multi-region when you want to serve content to data consumers that are outside of the Google network and distributed across large geographic areas, or when you want the higher availability that comes with being geo-redundant. which is exactly the case.


***

## Q111
```
Your company acquired a healthcare startup and must retain its customers' medical information for up to 4 more years,
 depending on when it was created. 
Your corporate policy is to securely retain this data, and then delete it as soon as regulations allow.
Which approach should you take?

A. Store the data in Google Drive and manually delete records as they expire.
B. Anonymize the data using the Cloud Data Loss Prevention API and store it indefinitely.
C. Store the data in Cloud Storage and use lifecycle management to delete files when they expire.
D. Store the data in Cloud Storage and run a nightly batch script that deletes all expired data.
```

### Feedback
* Correct Answer: C


***

## Q112
```
You are deploying a PHP App Engine Standard service with SQL as the backend. 
You want to minimize the number of queries to the database.
What should you do?

A. Set the memcache service level to dedicated. Create a key from the hash of the query, and return database values from memcache before issuing a query to Cloud SQL.
B. Set the memcache service level to dedicated. Create a cron task that runs every minute to populate the cache with keys containing query results.
C. Set the memcache service level to shared. Create a cron task that runs every minute to save all expected queries to a key called "cached-queries".
D. Set the memcache service level to shared. Create a key called "cached-queries", and return database values from the key before using a query to Cloud SQL.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/appengine/docs/standard/php/memcache/using
* https://cloud.google.com/appengine/docs/standard/python/migrate-to-python3/memcache-to-memorystore#distribute_load_across_the_keyspace

***

## Q113
```
You need to ensure reliability for your application and operations by supporting reliable task a scheduling for compute on GCP. 
Leveraging Google best practices, what should you do?

A. Using the Cron service provided by App Engine, publishing messages directly to a message-processing utility service running on Compute Engine instances.
B. Using the Cron service provided by App Engine, publish messages to a Cloud Pub/Sub topic. Subscribe to that topic using a message-processing utility service running on Compute Engine instances.
C. Using the Cron service provided by Google Kubernetes Engine (GKE), publish messages directly to a message-processing utility service running on Compute Engine instances.
D. Using the Cron service provided by GKE, publish messages to a Cloud Pub/Sub topic. Subscribe to that topic using a message-processing utility service running on Compute Engine instances.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/solutions/reliable-task-scheduling-compute-engine

***

## Q114
```
Your company is building a new architecture to support its data-centric business focus. 
You are responsible for setting up the network. 
Your company's mobile and web-facing applications will be deployed on-premises, and all data analysis will be conducted in GCP. 
The plan is to process and load 7 years of archived .csv files totaling 900 TB of data and then continue loading 10 TB of data daily. 
You currently have an existing 100-MB internet connection.
What actions will meet your company's needs?

A. Compress and upload both archived files and files uploaded daily using the qsutil ""m option.
B. Lease a Transfer Appliance, upload archived files to it, and send it, and send it to Google to transfer archived data to Cloud Storage. Establish a connection with Google using a Dedicated Interconnect or Direct Peering connection and use it to upload files daily.
C. Lease a Transfer Appliance, upload archived files to it, and send it, and send it to Google to transfer archived data to Cloud Storage. Establish one Cloud VPN Tunnel to VPC networks over the public internet, and compares and upload files daily using the gsutil ""m option.
D. Lease a Transfer Appliance, upload archived files to it, and send it to Google to transfer archived data to Cloud Storage. Establish a Cloud VPN Tunnel to VPC networks over the public internet, and compress and upload files daily.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/solutions/migration-to-google-cloud-transferring-your-large-datasets

***

## Q115
```
You are developing a globally scaled frontend for a legacy streaming backend data API. 
This API expects events in strict chronological order with no repeat data for proper processing.
Which products should you deploy to ensure guaranteed-once FIFO (first-in, first-out) delivery of data?

A. Cloud Pub/Sub alone
B. Cloud Pub/Sub to Cloud DataFlow
C. Cloud Pub/Sub to Stackdriver
D. Cloud Pub/Sub to Cloud SQL
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/pubsub/docs/ordering
  * If order of processing is important, then subscribers would need to coordinate through some ACID storage system such as Cloud Firestore or Cloud SQL.
* https://cloud.google.com/pubsub/docs/faq#order
* https://cloud.google.com/dataflow/docs/concepts/streaming-with-cloud-pubsub#integration-features
* https://cloud.google.com/solutions/data-lifecycle-cloud-platform

