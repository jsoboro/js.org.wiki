# Topic 2 - Case Studies

## Links
* https://www.examtopics.com/exams/google/professional-cloud-architect/view/34/

***

# Mountkirk Games

## Q1
```
Mountkirk Games wants you to design their new testing strategy. 
How should the test coverage differ from their existing backends on the other platforms?

A. Tests should scale well beyond the prior approaches
B. Unit tests are no longer required, only end-to-end tests
C. Tests should be applied after the release is in the production environment
D. Tests should include directly testing the Google Cloud Platform (GCP) infrastructure
```

### Feedback
* Correct Answer: A
* A few of their games were more popular than expected, and they had problems scaling their application servers, MySQL databases, and analytics tools.
Requirements for Game Analytics Platform include: Dynamically scale up or down based on game activity

### References
* 

***

## Q2
```
Mountkirk Games has deployed their new backend on Google Cloud Platform (GCP). 
You want to create a through testing process for new versions of the backend before they are released to the public. 
You want the testing environment to scale in an economical way. 
How should you design the process?

A. Create a scalable environment in GCP for simulating production load
B. Use the existing infrastructure to test the GCP-based backend at scale
C. Build stress tests into each component of your application using resources internal to GCP to simulate load
D. Create a set of static environments in GCP to test different levels of load - for example, high, medium, and low
```

### Feedback
* Correct Answer: A
* A: is correct because simulating production load in GCP can scale in an economical way.
* B: is not correct because one of the pain points about the existing infrastructure was precisely that the environment did not scale well.
* C: is not correct because it is a best practice to have a clear separation between test and production environments. Generating test load should not be done from a production environment. 
* D: is not correct because Mountkirk Games wants the testing environment to scale as needed. Defining several static environments for specific levels of load goes against this requirement.


***

## Q3
```
Mountkirk Games wants to set up a continuous delivery pipeline. 
Their architecture includes many small services that they want to be able to update and roll back quickly. 
Mountkirk Games has the following requirements:
✑ Services are deployed redundantly across multiple regions in the US and Europe
✑ Only frontend services are exposed on the public internet
✑ They can provide a single frontend IP for their fleet of services
✑ Deployment artifacts are immutable
Which set of products should they use?

A. Google Cloud Storage, Google Cloud Dataflow, Google Compute Engine
B. Google Cloud Storage, Google App Engine, Google Network Load Balancer
C. Google Container Registry, Google Kubernetes Engine, Google Cloud Load Balancing
D. Google Cloud Functions, Google Cloud Pub/Sub, Google Cloud Deployment Manager
```

### Feedback
* Correct Answer: C
* A: is not correct because Mountkirk Games wants to set up a continuous delivery pipeline, not a data processing pipeline. Cloud Dataflow is a fully managed service for creating data processing pipelines.
* B: is not correct because a Cloud Load Balancer distributes traffic to Compute Engine instances. App Engine and Cloud Load Balancer are parts of different solutions.
* C: is correct because:
-Google Kubernetes Engine is ideal for deploying small services that can be updated and rolled back quickly. It is a best practice to manage services using immutable containers.
-Cloud Load Balancing supports globally distributed services across multiple regions. It provides a single global IP address that can be used in DNS records. Using URL Maps, the requests can be routed to only the services that Mountkirk wants to expose.
-Container Registry is a single place for a team to manage Docker images for the services.
* D: is not correct because you cannot reserve a single frontend IP for cloud functions. When deployed, an HTTP-triggered cloud function creates an endpoint with an automatically assigned IP.

***

## Q4
```
Mountkirk Games' gaming servers are not automatically scaling properly. 
Last month, they rolled out a new feature, which suddenly became very popular. 
A record number of users are trying to use the service, but many of them are getting 503 errors and very slow response times. 
What should they investigate first?

A. Verify that the database is online
B. Verify that the project quota hasn't been exceeded
C. Verify that the new feature code did not introduce any performance bugs
D. Verify that the load-testing team is not running their tool against production
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/kubernetes-engine/quotas (Quotas for GKE)
* https://cloud.google.com/compute/quotas (Quotas for GCE)

***

## Q5
```
Mountkirk Games needs to create a repeatable and configurable mechanism for deploying isolated application environments. 
Developers and testers can access each other's environments and resources, but they cannot access staging or production resources. 
The staging environment needs access to some services from production. 
What should you do to isolate development environments from staging and production?

A. Create a project for development and test and another for staging and production
B. Create a network for development and test and another for staging and production
C. Create one subnetwork for development and another for staging and production
D. Create one project for development, a second for staging and a third for production
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/appengine/docs/standard/go/creating-separate-dev-environments
* https://cloud.google.com/docs/enterprise/best-practices-for-enterprise-organizations#project-structure

***

## Q6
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
* Correct Answer: B
* Ingest millions of streaming events per second from anywhere in the world with Cloud Pub/Sub, powered by Google's unique, high-speed private network. Process the streams with Cloud Dataflow to ensure reliable, exactly-once, low-latency data transformation. Stream the transformed data into BigQuery, the cloud-native data warehousing service, for immediate analysis via SQL or popular visualization tools.
* From scenario: They plan to deploy the game's backend on Google Compute Engine so they can capture streaming metrics, run intensive analytics.
Requirements for Game Analytics Platform
  1. Dynamically scale up or down based on game activity
  2. Process incoming data on the fly directly from the game servers
  3. Process data that arrives late because of slow mobile networks
  4. Allow SQL queries to access at least 10 TB of historical data
  5. Process files that are regularly uploaded by users' mobile devices
  6. Use only fully managed services

### References
* https://cloud.google.com/solutions/big-data/stream-analytics/

***

## Q7
```
For this question, refer to the Mountkirk Games case study. 
Mountkirk Games wants to migrate from their current analytics and statistics reporting model
 to one that meets their technical requirements on Google Cloud Platform. 
Which two steps should be part of their migration plan? (Choose two.)

A. Evaluate the impact of migrating their current batch ETL code to Cloud Dataflow.
B. Write a schema migration plan to denormalize data for better performance in BigQuery.
C. Draw an architecture diagram that shows how to move from a single MySQL database to a MySQL cluster.
D. Load 10 TB of analytics data from a previous game into a Cloud SQL instance, and run test queries against the full dataset to confirm that they complete successfully.
E. Integrate Cloud Armor to defend against possible SQL injection attacks in analytics files uploaded to Cloud Storage.
```

### Feedback
* Correct Answer: AB

### References
* https://cloud.google.com/bigquery/docs/loading-data#loading_denormalized_nested_and_repeated_data

***

## Q8
```
For this question, refer to the Mountkirk Games case study. 
You need to analyze and define the technical architecture for the compute workloads for your company, Mountkirk Games. 
Considering the Mountkirk Games business and technical requirements, what should you do?

A. Create network load balancers. Use preemptible Compute Engine instances.
B. Create network load balancers. Use non-preemptible Compute Engine instances.
C. Create a global load balancer with managed instance groups and autoscaling policies. Use preemptible Compute Engine instances.
D. Create a global load balancer with managed instance groups and autoscaling policies. Use non-preemptible Compute Engine instances.
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/compute/docs/instances/preemptible#limitations

***

## Q9
```
For this question, refer to the Mountkirk Games case study. 
Mountkirk Games wants to design their solution for the future
 in order to take advantage of cloud and technology improvements as they become available. 
Which two steps should they take? (Choose two.)

A. Store as much analytics and game activity data as financially feasible today so it can be used to train machine learning models to predict user behavior in the future. 
B. Begin packaging their game backend artifacts in container images and running them on Kubernetes Engine to improve the availability to scale up or down based on game activity. 
C. Set up a CI/CD pipeline using Jenkins and Spinnaker to automate canary deployments and improve development velocity. 
D. Adopt a schema versioning tool to reduce downtime when adding new game features that require storing additional player data in the database. 
E. Implement a weekly rolling maintenance process for the Linux virtual machines so they can apply critical kernel patches and package updates and reduce the risk of 0-day vulnerabilities. 
```

### Feedback
* Correct Answer: AB
* Compare: BC

### References
* 

***

## Q10
```
For this question, refer to the Mountkirk Games case study. 
Mountkirk Games wants you to design a way to test the analytics platform's resilience to changes in mobile network latency. 
What should you do?

A. Deploy failure injection software to the game analytics platform that can inject additional latency to mobile client analytics traffic. 
B. Build a test client that can be run from a mobile phone emulator on a Compute Engine virtual machine, and run multiple copies in Google Cloud Platform regions all over the world to generate realistic traffic. 
C. Add the ability to introduce a random amount of delay before beginning to process analytics files uploaded from mobile devices. 
D. Create an opt-in beta of the game that runs on players' mobile devices and collects response times from analytics endpoints running in Google Cloud Platform regions all over the world. 
```

### Feedback
* Correct Answer: A
  * A-> We want to test the resilience of analytics due to latency in mobile network.
  * B-> We are not conducting a stress test.
  * C-> Introducing the delay after files are uploaded from mobile network, won't help in objective.
  * D-> Obviously NO.

### References
* https://cloud.google.com/solutions/scalable-and-resilient-apps#test_your_resilience

***

## Q11
```
For this question, refer to the Mountkirk Games case study. 
You need to analyze and define the technical architecture for the database workloads for your company, Mountkirk Games. 
Considering the business and technical requirements, what should you do?

A. Use Cloud SQL for time series data, and use Cloud Bigtable for historical data queries.
B. Use Cloud SQL to replace MySQL, and use Cloud Spanner for historical data queries.
C. Use Cloud Bigtable to replace MySQL, and use BigQuery for historical data queries.
D. Use Cloud Bigtable for time series data, use Cloud Spanner for transactional data, and use BigQuery for historical data queries.
```

### Feedback
* Correct Answer: D


***

## Q12
```
For this question, refer to the Mountkirk Games case study. 
Which managed storage option meets Mountkirk's technical requirement for storing game activity in a time series database service?

A. Cloud Bigtable
B. Cloud Spanner
C. BigQuery
D. Cloud Datastore
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q13
```
For this question, refer to the Mountkirk Games case study. 
You are in charge of the new Game Backend Platform architecture. 
The game communicates with the backend over a REST API.
You want to follow Google-recommended practices. How should you design the backend?

A. Create an instance template for the backend. For every region, deploy it on a multi-zone managed instance group. Use an L4 load balancer.
B. Create an instance template for the backend. For every region, deploy it on a single-zone managed instance group. Use an L4 load balancer.
C. Create an instance template for the backend. For every region, deploy it on a multi-zone managed instance group. Use an L7 load balancer.
D. Create an instance template for the backend. For every region, deploy it on a single-zone managed instance group. Use an L7 load balancer.
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/solutions/gaming/cloud-game-infrastructure#dedicated_game_server

***

# TerramEarth

## Q1
```
TerramEarth's CTO wants to use the raw data from connected vehicles
 to help identify approximately when a vehicle in the field will have a catastrophic failure. 
You want to allow analysts to centrally query the vehicle data. 
Which architecture should you recommend? 
```
A.
![0002100001](https://user-images.githubusercontent.com/5706596/103482024-c15e4480-4e21-11eb-9b53-ec29556a84d1.png)

B.
![0002200001](https://user-images.githubusercontent.com/5706596/103482057-da66f580-4e21-11eb-96e2-fe769c6eb466.png)

C.
![0002300001](https://user-images.githubusercontent.com/5706596/103482058-db982280-4e21-11eb-8563-afadc0ac89d4.png)

D.
![0002400001](https://user-images.githubusercontent.com/5706596/103482059-db982280-4e21-11eb-984f-d3ab4214bc3f.png)

### Feedback
* Correct Answer: B

### References
* https://stackoverflow.com/questions/54143800/how-to-do-ftp-server-ingest-load-balancing-in-gcp

***

## Q2
```
The TerramEarth development team wants to create an API to meet the company's business requirements. 
You want the development team to focus their development effort on business value versus creating a custom framework. 
Which method should they use? 

A. Use Google App Engine with Google Cloud Endpoints. Focus on an API for dealers and partners
B. Use Google App Engine with a JAX-RS Jersey Java-based framework. Focus on an API for the public
C. Use Google App Engine with the Swagger (Open API Specification) framework. Focus on an API for the public
D. Use Google Container Engine with a Django Python container. Focus on an API for the public
E. Use Google Container Engine with a Tomcat container with the Swagger (Open API Specification) framework. Focus on an API for dealers and partners
```

### Feedback
* Correct Answer: A


***

## Q3
```
Your development team has created a structured API to retrieve vehicle data. 
They want to allow third parties to develop tools for dealerships that use this vehicle event data. 
You want to support delegated authorization against this data. 
What should you do? 

A. Build or leverage an OAuth-compatible access control system
B. Build SAML 2.0 SSO compatibility into your authentication system
C. Restrict data access based on the source IP address of the partner systems
D. Create secondary credentials for each dealer that can be given to the trusted third party
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/docs/enterprise/best-practices-for-enterprise-organizations#delegate_application_authorization_with_oauth2
* https://cloud.google.com/appengine/docs/flexible/go/authorizing-apps

***

## Q4
```
TerramEarth plans to connect all 20 million vehicles in the field to the cloud. 
This increases the volume to 20 million 600 byte records a second for 40 TB an hour. 
How should you design the data ingestion? 

A. Vehicles write data directly to GCS
B. Vehicles write data directly to Google Cloud Pub/Sub
C. Vehicles stream data directly to Google BigQuery
D. Vehicles continue to write data using the existing system (FTP)
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/solutions/designing-connected-vehicle-platform#data_ingestion

***

## Q5
```
You analyzed TerramEarth's business requirement to reduce downtime, 
 and found that they can achieve a majority of time saving by reducing customer's wait time for parts. 
You decided to focus on reduction of the 3 weeks aggregate reporting time. 
Which modifications to the company's processes should you recommend? 

A. Migrate from CSV to binary format, migrate from FTP to SFTP transport, and develop machine learning analysis of metrics
B. Migrate from FTP to streaming transport, migrate from CSV to binary format, and develop machine learning analysis of metrics
C. Increase fleet cellular connectivity to 80%, migrate from FTP to streaming transport, and develop machine learning analysis of metrics
D. Migrate from FTP to SFTP transport, develop machine learning analysis of metrics, and increase dealer local inventory by a fixed factor
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/storage/docs/streaming
* https://cloud.google.com/bigquery/docs/loading-data
  * Cloud Storage supports streaming transfers with the gsutil tool or boto library, based on HTTP chunked transfer encoding. Streaming data lets you stream data to and from your Cloud Storage account as soon as it becomes available without requiring that the data be first saved to a separate file. Streaming transfers are useful if you have a process that generates data and you do not want to buffer it locally before uploading it, or if you want to send the result from a computational pipeline directly into Cloud Storage.

***

## Q6
```
Which of TerramEarth's legacy enterprise processes will experience significant change
 as a result of increased Google Cloud Platform adoption?

A. Opex/capex allocation, LAN changes, capacity planning
B. Capacity planning, TCO calculations, opex/capex allocation
C. Capacity planning, utilization measurement, data center expansion
D. Data Center expansion, TCO calculations, utilization measurement
```

### Feedback
* Correct Answer: B

### References
* 

***

## Q7
```
To speed up data retrieval, more vehicles will be upgraded to cellular connections and be able to transmit data to the ETL process. 
The current FTP process is error-prone and restarts the data transfer from the start of the file when connections fail, which happens often. 
You want to improve the reliability of the solution and minimize data transfer time on the cellular connections.
What should you do?

A. Use one Google Container Engine cluster of FTP servers. Save the data to a Multi-Regional bucket. Run the ETL process using data in the bucket
B. Use multiple Google Container Engine clusters running FTP servers located in different regions. Save the data to Multi-Regional buckets in US, EU, and Asia. Run the ETL process using the data in the bucket
C. Directly transfer the files to different Google Cloud Multi-Regional Storage bucket locations in US, EU, and Asia using Google APIs over HTTP(S). Run the ETL process using the data in the bucket
D. Directly transfer the files to a different Google Cloud Regional Storage bucket location in US, EU, and Asia using Google APIs over HTTP(S). Run the ETL process to retrieve the data from each Regional bucket
```

### Feedback
* Correct Answer: C
* Compare: D

### References
* https://cloud.google.com/storage/docs/storage-classes#multi-regional
* https://cloud.google.com/storage/docs/locations

***

## Q8
```
TerramEarth's 20 million vehicles are scattered around the world. Based on the vehicle's location, 
its telemetry data is stored in a Google Cloud Storage (GCS) regional bucket (US, Europe, or Asia). 
The CTO has asked you to run a report on the raw telemetry data to determine why vehicles are breaking down after 100 K miles. 
You want to run this job on all the data. What is the most cost-effective way to run this job?
 
A. Move all the data into 1 zone, then launch a Cloud Dataproc cluster to run the job
B. Move all the data into 1 region, then launch a Google Cloud Dataproc cluster to run the job
C. Launch a cluster in each region to preprocess and compress the raw data, then move the data into a multi-region bucket and use a Dataproc cluster to finish the job
D. Launch a cluster in each region to preprocess and compress the raw data, then move the data into a region bucket and use a Cloud Dataproc cluster to finish the job
```

### Feedback
* Correct Answer: D

### References
* Storageguarantees 2 replicates which are geo diverse (100 miles apart) which can get better remote latency and availability.
More importantly, is that multiregional heavily leverages Edge caching and CDNs to provide the content to the end users.
All this redundancy and caching means that Multiregional comes with overhead to sync and ensure consistency between geo-diverse areas. As such, it's much better for write-once-read-many scenarios. This means frequently accessed (e.g. "hot" objects) around the world, such as website content, streaming videos, gaming or mobile applications.
  * https://medium.com/google-cloud/google-cloud-storage-what-bucket-class-for-the-best-performance-5c847ac8f9f2

***

## Q9
```
TerramEarth has equipped all connected trucks with servers and sensors to collect telemetry data. 
Next year they want to use the data to train machine learning models. 
They want to store this data in the cloud while reducing costs.
What should they do?

A. Have the vehicle's computer compress the data in hourly snapshots, and store it in a Google Cloud Storage (GCS) Nearline bucket
B. Push the telemetry data in real-time to a streaming dataflow job that compresses the data, and store it in Google BigQuery
C. Push the telemetry data in real-time to a streaming dataflow job that compresses the data, and store it in Cloud Bigtable
D. Have the vehicle's computer compress the data in hourly snapshots, and store it in a GCS Coldline bucket

```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/storage/pricing
* Storage is the best choice for data that you plan to access at most once a year, due to its slightly lower availability, 90-day minimum storage duration, costs for data access, and higher per-operation costs. For example:
Cold Data Storage - Infrequently accessed data, such as data stored for legal or regulatory reasons, can be stored at low cost as Coldline Storage, and be available when you need it.
Disaster recovery - In the event of a disaster recovery event, recovery time is key. Cloud Storage provides low latency access to data stored as Coldline Storage.
  * https://cloud.google.com/storage/docs/storage-classes
* They collect 9TB per day from connected devices, that means 9 TB x 365 days = 3,285.00 TB per year. If they will use all stored data for ML training "data retrieval size" will be equal to "total amount of storage" . Nearline and Coldline have same Class A operations pricing (storage.*.insert) but Nearline is cheaper than Coldline for Class B operations (storage.*.get) 
  * https://cloud.google.com/storage/pricing
  * Also please use pricing calculator https://cloud.google.com/products/calculator.
* On the other hand, if you compress data in hourly snapshots , 22 hours x 200,000 vehicle you will see 4,400,000 files in one bucket per day. Last but not least :) You have to deal many compressed files when you want to train your ML.

***

## Q10
```
Your agricultural division is experimenting with fully autonomous vehicles. 
You want your architecture to promote strong security during vehicle operation.
Which two architectures should you consider? (Choose two.)
 
A. Treat every micro service call between modules on the vehicle as untrusted.
B. Require IPv6 for connectivity to ensure a secure address space.
C. Use a trusted platform module (TPM) and verify firmware and binaries on boot.
D. Use a functional programming language to isolate code execution cycles.
E. Use multiple connectivity subsystems for redundancy.
F. Enclose the vehicle's drive electronics in a Faraday cage to isolate chips.
```

### Feedback
* Correct Answer: AC

### References
* The answer from Google (with different order)
```
A is correct because this improves system security by making it more resistant to hacking, especially through man-in-the-middle attacks between modules.

B is not correct because IPv6 doesn't have any impact on the security during vehicle operation, although it improves system scalability and simplicity.

C is correct because this improves system security by making it more resistant to hacking, especially rootkits or other kinds of corruption by malicious actors.

D is not correct because merely using a functional programming language doesn't guarantee a more secure level of execution isolation. Any impact on security from this decision would be incidental at best.

E is not correct because this improves system durability, but it doesn't have any impact on the security during vehicle operation.

F is not correct because it doesn't have any impact on the security during vehicle operation, although it improves system durability.
```

***

## Q11
```
Operational parameters such as oil pressure are adjustable on each of TerramEarth's vehicles
 to increase their efficiency, depending on their environmental conditions. 
Your primary goal is to increase the operating efficiency of all 20 million cellular and unconnected vehicles in the field.
How can you accomplish this goal?

A. Have you engineers inspect the data for patterns, and then create an algorithm with rules that make operational adjustments automatically
B. Capture all operating data, train machine learning models that identify ideal operations, and run locally to make operational adjustments automatically
C. Implement a Google Cloud Dataflow streaming job with a sliding window, and use Google Cloud Messaging (GCM) to make operational adjustments automatically
D. Capture all operating data, train machine learning models that identify ideal operations, and host in Google Cloud Machine Learning (ML) Platform to make operational adjustments automatically
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/customers/ocado/
* D-> Capture all data, run ML on this data, identify the ideal conditions. You can push adjustments either via IOT (for connected vehicles) or via maintenance ports for unconnected vehicles.

***

## Q12
```
For this question, refer to the TerramEarth case study. 
To be compliant with European GDPR regulation, TerramEarth is required to delete data generated from its
European customers after a period of 36 months when it contains personal data. 
In the new architecture, this data will be stored in both Cloud Storage and BigQuery. 
What should you do?

A. Create a BigQuery table for the European data, and set the table retention period to 36 months. For Cloud Storage, use gsutil to enable lifecycle management using a DELETE action with an Age condition of 36 months.
B. Create a BigQuery table for the European data, and set the table retention period to 36 months. For Cloud Storage, use gsutil to create a SetStorageClass to NONE action when with an Age condition of 36 months.
C. Create a BigQuery time-partitioned table for the European data, and set the partition expiration period to 36 months. For Cloud Storage, use gsutil to enable lifecycle management using a DELETE action with an Age condition of 36 months.
D. Create a BigQuery time-partitioned table for the European data, and set the partition period to 36 months. For Cloud Storage, use gsutil to create a SetStorageClass to NONE action with an Age condition of 36 months.
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/bigquery/docs/managing-partitioned-tables#partition-expiration
* https://cloud.google.com/storage/docs/changing-storage-classes 
* https://cloud.google.com/storage/docs/storage-classes
* https://cloud.google.com/storage/docs/lifecycle
* https://cloud.google.com/bigquery/docs/best-practices-storage#use_the_expiration_settings_to_remove_unneeded_tables_and_partitions

***

## Q13
```
For this question, refer to the TerramEarth case study. 
TerramEarth has decided to store data files in Cloud Storage. 
You need to configure Cloud Storage lifecycle rule to store 1 year of data and minimize file storage cost.
Which two actions should you take?

A. Create a Cloud Storage lifecycle rule with Age: "30", Storage Class: "Standard", and Action: "Set to Coldline", and create a second GCS life-cycle rule with Age: "365", Storage Class: "Coldline", and Action: "Delete".
B. Create a Cloud Storage lifecycle rule with Age: "30", Storage Class: "Coldline", and Action: "Set to Nearline", and create a second GCS life-cycle rule with Age: "91", Storage Class: "Coldline", and Action: "Set to Nearline".
C. Create a Cloud Storage lifecycle rule with Age: "90", Storage Class: "Standard", and Action: "Set to Nearline", and create a second GCS life-cycle rule with Age: "91", Storage Class: "Nearline", and Action: "Set to Coldline".
D. Create a Cloud Storage lifecycle rule with Age: "30", Storage Class: "Standard", and Action: "Set to Coldline", and create a second GCS life-cycle rule with Age: "365", Storage Class: "Nearline", and Action: "Delete".
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q14
```
For this question, refer to the TerramEarth case study. 
You need to implement a reliable, scalable GCP solution for the data warehouse for your company, TerramEarth.
Considering the TerramEarth business and technical requirements, what should you do?

A. Replace the existing data warehouse with BigQuery. Use table partitioning.
B. Replace the existing data warehouse with a Compute Engine instance with 96 CPUs. 
C. Replace the existing data warehouse with BigQuery. Use federated data sources. 
D. Replace the existing data warehouse with a Compute Engine instance with 96 CPUs. Add an additional Compute Engine preemptible instance with 32 CPUs.
```

### Feedback
* Correct Answer: A

### References
* BigQuery is serverless, highly scalable, and cost-effective multi-cloud data warehouse designed for this type of workload and is the right choice for our requirement. Enabling table partitioning ensures that data is stored in relevant partitions and gives you the ability to delete unwanted partitions rather than deleting individual records. A perfect example is time-based partitioning that lets you delete say data older than 1 year which is no longer required.
* https://cloud.google.com/solutions/bigquery-data-warehouse
* https://cloud.google.com/solutions/bigquery-data-warehouse#partitioning_tables
* https://cloud.google.com/solutions/bigquery-data-warehouse#external_sources
* https://cloud.google.com/bigquery/external-data-sources
* https://cloud.google.com/blog/products/gcp/accessing-external-federated-data-sources-with-bigquerys-data-access-layer

***

## Q15
```
For this question, refer to the TerramEarth case study. 
A new architecture that writes all incoming data to BigQuery has been introduced. 
You notice that the data is dirty, and want to ensure data quality on an automated daily basis while managing cost.
What should you do?

A. Set up a streaming Cloud Dataflow job, receiving data by the ingestion process. Clean the data in a Cloud Dataflow pipeline.
B. Create a Cloud Function that reads data from BigQuery and cleans it. Trigger it. Trigger the Cloud Function from a Compute Engine instance.
C. Create a SQL statement on the data in BigQuery, and save it as a view. Run the view daily, and save the result to a new table.
D. Use Cloud Dataprep and configure the BigQuery tables as the source. Schedule a daily job to clean the data.
```

### Feedback
* Correct Answer: A
* Compare: D

### References
* https://cloud.google.com/dataprep
* A is the correct answer e.g. When gathering information from the real world, the data will often contain errors, omissions, or inconsistencies that should be corrected before you can analyze it effectively. Instead of doing it by hand, or performing a separate cleansing step, Google Cloud Dataflow allows you to define simple functions that can cleanse your data in a pipeline, which you can plug into your data ingestion pipeline for automatic cleansing.
  * https://cloud.google.com/community/tutorials/data-science-preprocessing
https://cloud.google.com/blog/products/gcp/guide-to-common-cloud-dataflow-use-case-patterns-part-1
Pattern: Dealing with bad data
Description:
You should always defensively plan for bad or unexpectedly shaped data. A production system not only needs to guard against invalid input in a try-catch block but also to preserve that data for future re-processing.
* https://cloud.google.com/community/tutorials/data-science-preprocessing

***

## Q16
```
For this question, refer to the TerramEarth case study. 
Considering the technical requirements, how should you reduce the unplanned vehicle downtime in GCP?

A. Use BigQuery as the data warehouse. Connect all vehicles to the network and stream data into BigQuery using Cloud Pub/Sub and Cloud Dataflow. Use Google Data Studio for analysis and reporting.
B. Use BigQuery as the data warehouse. Connect all vehicles to the network and upload gzip files to a Multi-Regional Cloud Storage bucket using gcloud. Use Google Data Studio for analysis and reporting.
C. Use Cloud Dataproc Hive as the data warehouse. Upload gzip files to a MultiRegional Cloud Storage bucket. Upload this data into BigQuery using gcloud. Use Google data Studio for analysis and reporting.
D. Use Cloud Dataproc Hive as the data warehouse. Directly stream data into prtitioned Hive tables. Use Pig scripts to analyze data.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/solutions/designing-connected-vehicle-platform

***

## Q17
```
For this question, refer to the TerramEarth case study. 
You are asked to design a new architecture for the ingestion of the data of the 200,000 vehicles
 that are connected to a cellular network. 
You want to follow Google-recommended practices.
Considering the technical requirements, which components should you use for the ingestion of the data?

A. Google Kubernetes Engine with an SSL Ingress
B. Cloud IoT Core with public/private key pairs
C. Compute Engine with project-wide SSH keys
D. Compute Engine with specific SSH keys
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/iot/docs/how-tos/credentials/keys
* https://cloud.google.com/community/tutorials/cloud-iot-prometheus-monitoring
* https://cloud.google.com/iot/docs/concepts/device-security
* https://cloud.google.com/solutions/designing-connected-vehicle-platform

***

# Dress4Win


## Q1
```
The Dress4Win security team has disabled external SSH access into production virtual machines (VMs) on Google Cloud Platform (GCP).
The operations team needs to remotely manage the VMs, build and push Docker containers,
 and manage Google Cloud Storage objects.
What can they do?

A. Grant the operations engineer access to use Google Cloud Shell.
B. Configure a VPN connection to GCP to allow SSH access to the cloud VMs.
C. Develop a new access request process that grants temporary SSH access to cloud VMs when an operations engineer needs to perform a task.
D. Have the development team build an API service that allows the operations team to execute specific remote procedure calls to accomplish their tasks.
```

### Feedback
* Correct Answer: A

### References
* A - The operations team doesn't actually need SSH access to manage VMs. All it needs is Cloud Shell with the Cloud SDK and gcloud tools. Cloud Shell provides all the tools for managing Compute Engine instances. In this case the assumption that SSH access is needed is incorrect.
  * Business requirement: "Improve security by defining and adhering to a set of security and Identity and Access Management (IAM) best practices for cloud."
* B - A VPN is a way to connect from remote to the internal IP of an instance. If SSH is blocked everywhere, this work-around won't help.
* C - Developing an application that would use the Cloud API would be redundant with the gcloud command line tool.
* D - An application the provides temporary access to SSH is basically just violating the security practices.

***

## Q2
```
At Dress4Win, an operations engineer wants to create a low-cost solution to remotely archive copies of database backup files.
The database files are compressed tar files stored in their current data center.
How should he proceed?

A. Create a cron script using gsutil to copy the files to a Coldline Storage bucket.
B. Create a cron script using gsutil to copy the files to a Regional Storage bucket.
C. Create a Cloud Storage Transfer Service Job to copy the files to a Coldline Storage bucket.
D. Create a Cloud Storage Transfer Service job to copy the files to a Regional Storage bucket.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/storage-transfer/docs/overview
* https://cloud.google.com/storage-transfer/docs/overview#gsutil
* https://cloud.google.com/storage-transfer-service
* https://cloud.google.com/storage-transfer/docs/on-prem-overview
* Follow these rules of thumb when deciding whether to use gsutil or Storage Transfer Service:
  * When transferring data from an on-premises location, use gsutil.
  * When transferring data from another cloud storage provider, use Storage Transfer Service.
  * Otherwise, evaluate both tools with respect to your specific scenario. Use this guidance as a starting point.
  * The specific details of your transfer scenario will also help you determine which tool is more appropriate.

***

## Q3
```
Dress4Win has asked you to recommend machine types they should deploy their application servers to.
How should you proceed?

A. Perform a mapping of the on-premises physical hardware cores and RAM to the nearest machine types in the cloud.
B. Recommend that Dress4Win deploy application servers to machine types that offer the highest RAM to CPU ratio available.
C. Recommend that Dress4Win deploy into production with the smallest instances available, monitor them over time, and scale the machine type up until the desired performance is reached. 
D. Identify the number of virtual cores and RAM associated with the application server virtual machines align them to a custom machine type in the cloud, monitor performance, and scale the machine types up until the desired performance is reached.
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/solutions/resource-mappings-from-on-premises-hardware-to-gcp#map-resources

***

## Q4
```
As part of Dress4Win's plans to migrate to the cloud, 
 they want to be able to set up a managed logging and monitoring system so they can handle spikes in their traffic load.
They want to ensure that:
 * The infrastructure can be notified when it needs to scale up and down to handle the ebb and flow of usage throughout the day
 * Their administrators are notified automatically when their application reports errors.
 * They can filter their aggregated logs down in order to debug one piece of the application across many hosts
Which Google StackDriver features should they use?

A. Logging, Alerts, Insights, Debug
B. Monitoring, Trace, Debug, Logging
C. Monitoring, Logging, Alerts, Error Reporting
D. Monitoring, Logging, Debug, Error Report
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/monitoring
* https://cloud.google.com/error-reporting
* https://cloud.google.com/logging

***

## Q5
```
Dress4Win would like to become familiar with deploying applications to the cloud by successfully deploying some applications quickly, as is. 
They have asked for your recommendation.
What should you advise?

A. Identify self-contained applications with external dependencies as a first move to the cloud.
B. Identify enterprise applications with internal dependencies and recommend these as a first move to the cloud.
C. Suggest moving their in-house databases to the cloud and continue serving requests to on-premise applications.
D. Recommend moving their message queuing servers to the cloud and continue handling requests to on-premise applications.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/blog/products/gcp/the-five-phases-of-migrating-to-google-cloud-platform
```
Phase 1: Asses
Phase2: Pilot - "This is the point where you take one or two applications, and try moving them"
Phase3 - Data - "Some people will tell you to move your applications first, then move your data, but we beg to differ. "
```
* Google says phase 2 should be a pilot which is exactly what the question is asking. You would not want to move an application with internal dependence, so B would be out because those dependencies would not be migrated yet. However, you could move an application with external dependencies because you could still reach out and grab them from the web.


***

## Q6
```
Dress4Win has asked you for advice on how to migrate their on-premises MySQL deployment to the cloud.
They want to minimize downtime and performance impact to their on-premises solution during the migration.
Which approach should you recommend?

A. Create a dump of the on-premises MySQL master server, and then shut it down, upload it to the cloud environment, and load into a new MySQL cluster.
B. Setup a MySQL replica server/slave in the cloud environment, and configure it for asynchronous replication from the MySQL master server on-premises until cutover.
C. Create a new MySQL cluster in the cloud, configure applications to begin writing to both on premises and cloud MySQL masters, and destroy the original cluster at cutover.
D. Create a dump of the MySQL replica server into the cloud environment, load it into: Google Cloud Datastore, and configure applications to read/write to Cloud Datastore at cutover.
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/sql/docs/mysql/replication/external-server

***

## Q7
```
Dress4Win has configured a new uptime check with Google Stackdriver for several of their legacy services. 
The Stackdriver dashboard is not reporting the services as healthy.
What should they do?

A. Install the Stackdriver agent on all of the legacy web servers.
B. In the Cloud Platform Console download the list of the uptime servers' IP addresses and create an inbound firewall rule
C. Configure their load balancer to pass through the User-Agent HTTP header when the value matches GoogleStackdriverMonitoring-UptimeChecks (https:// cloud.google.com/monitoring)
D. Configure their legacy web servers to allow requests that contain user-Agent HTTP header when the value matches GoogleStackdriverMonitoring- UptimeChecks (https://cloud.google.com/monitoring)
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/monitoring/uptime-checks#before_you_begin
  * Your use of uptime checks is affected by any firewalls protecting your service. If the resource you are checking isn't publicly available, you must configure the resource's firewall to permit incoming traffic from the uptime-check servers.
* https://cloud.google.com/monitoring/uptime-checks/using-uptime-checks#identifying_uptime-check_traffic

***

## Q8
```
As part of their new application experience, Dress4Win allows customers to upload images of themselves.
The customer has exclusive control over who may view these images.
Customers should be able to upload images with minimal latency and also be shown their images quickly on the main application page when they log in.
Which configuration should Dress4Win use?

A. Store image files in a Google Cloud Storage bucket. Use Google Cloud Datastore to maintain metadata that maps each customer's ID and their image files.
B. Store image files in a Google Cloud Storage bucket. Add custom metadata to the uploaded images in Cloud Storage that contains the customer's unique ID.
C. Use a distributed file system to store customers' images. As storage needs increase, add more persistent disks and/or nodes. Assign each customer a unique ID, which sets each file's owner attribute, ensuring privacy of images.
D. Use a distributed file system to store customers' images. As storage needs increase, add more persistent disks and/or nodes. Use a Google Cloud SQL database to maintain metadata that maps each customer's ID to their image files.
```

### Feedback
* Correct Answer: A


***

## Q9
```
Dress4Win has end-to-end tests covering 100% of their endpoints.
They want to ensure that the move to the cloud does not introduce any new bugs.
Which additional testing methods should the developers employ to prevent an outage?

A. They should enable Google Stackdriver Debugger on the application code to show errors in the code.
B. They should add additional unit tests and production scale load tests on their cloud staging environment.
C. They should run the end-to-end tests in the cloud staging environment to determine if the code is working as intended.
D. They should add canary tests so developers can measure how much of an impact the new release causes to latency.
```

### Feedback
* Correct Answer: C
* Compare : B

### References
* 

***

## Q10
```
You want to ensure Dress4Win's sales and tax records remain available for infrequent viewing by auditors for at least 10 years.
Cost optimization is your top priority. 
Which cloud services should you choose? 

A. Google Cloud Storage Coldline to store the data, and gsutil to access the data.
B. Google Cloud Storage Nearline to store the data, and gsutil to access the data.
C. Google Bigtabte with US or EU as location to store the data, and gcloud to access the data.
D. BigQuery to store the data, and a web server cluster in a managed instance group to access the data. Google Cloud SQL mirrored across two distinct regions to store the data, and a Redis cluster in a managed instance group to access the data.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/storage/docs/storage-classes

***

## Q11
```
The current Dress4win system architecture has high latency to some customers because it is located in one data center.
As of a future evaluation and optimizing for performance in the cloud,
 Dress4win wants to distribute its system architecture to multiple locations with Google cloud platform.
Which approach should they use?

A. Use regional managed instance groups and a global load balancer to increase performance because the regional managed instance group can grow instances in each region separately based on traffic.
B. Use a global load balancer with a set of virtual machines that forward the requests to a closer group of virtual machines managed by your operations team.
C. Use regional managed instance groups and a global load balancer to increase reliability by providing automatic failover between zones in different regions.
D. Use a global load balancer with a set of virtual machines that forward the requests to a closer group of virtual machines as part of a separate managed instance groups.
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/compute/docs/instance-groups/distributing-instances-with-regional-instance-groups

***

## Q12
```
For this question, refer to the Dress4Win case study. 
Dress4Win is expected to grow to 10 times its size in 1 year with a corresponding growth in data and traffic
 that mirrors the existing patterns of usage. 
The CIO has set the target of migrating production infrastructure to the cloud within the next 6 months. 
How will you configure the solution to scale for this growth without making major application changes and still maximize the ROI?

A. Migrate the web application layer to App Engine, and MySQL to Cloud Datastore, and NAS to Cloud Storage. Deploy RabbitMQ, and deploy Hadoop servers using Deployment Manager.
B. Migrate RabbitMQ to Cloud Pub/Sub, Hadoop to BigQuery, and NAS to Compute Engine with Persistent Disk storage. Deploy Tomcat, and deploy Nginx using Deployment Manager.
C. Implement managed instance groups for Tomcat and Nginx. Migrate MySQL to Cloud SQL, RabbitMQ to Cloud Pub/Sub, Hadoop to Cloud Dataproc, and NAS to Compute Engine with Persistent Disk storage.
D. Implement managed instance groups for the Tomcat and Nginx. Migrate MySQL to Cloud SQL, RabbitMQ to Cloud Pub/Sub, Hadoop to Cloud Dataproc, and NAS to Cloud Storage.
```

### Feedback
* Correct Answer: D

### References
* 

***

## Q13
```
For this question, refer to the Dress4Win case study. 
Considering the given business requirements, how would you automate the deployment of web and transactional data layers?

A. Deploy Nginx and Tomcat using Cloud Deployment Manager to Compute Engine. Deploy a Cloud SQL server to replace MySQL. Deploy Jenkins using Cloud Deployment Manager.
B. Deploy Nginx and Tomcat using Cloud Launcher. Deploy a MySQL server using Cloud Launcher. Deploy Jenkins to Compute Engine using Cloud Deployment Manager scripts.
C. Migrate Nginx and Tomcat to App Engine. Deploy a Cloud Datastore server to replace the MySQL server in a high-availability configuration. Deploy Jenkins to Compute Engine using Cloud Launcher.
D. Migrate Nginx and Tomcat to App Engine. Deploy a MySQL server using Cloud Launcher. Deploy Jenkins to Compute Engine using Cloud Launcher.
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q14
```
For this question, refer to the Dress4Win case study. 
Which of the compute services should be migrated as is and would still be an optimized architecture for performance in the cloud?

A. Web applications deployed using App Engine standard environment
B. RabbitMQ deployed using an unmanaged instance group
C. Hadoop/Spark deployed using Cloud Dataproc Regional in High Availability mode
D. Jenkins, monitoring, bastion hosts, security scanners services deployed on custom machine types
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/dataproc/docs/concepts/configuring-clusters/high-availability


***

## Q15
```
For this question, refer to the Dress4Win case study. 
To be legally compliant during an audit, Dress4Win must be able to give insights in all administrative actions
 that modify the configuration or metadata of resources on Google Cloud.
What should you do?

A. Use Stackdriver Trace to create a trace list analysis.
B. Use Stackdriver Monitoring to create a dashboard on the project's activity.
C. Enable Cloud Identity-Aware Proxy in all projects, and add the group of Administrators as a member.
D. Use the Activity page in the GCP Console and Stackdriver Logging to provide the required insight.
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/logging/docs/audit/
* Admin Activity audit logs contain log entries for API calls or other administrative actions that modify the configuration or metadata of resources. For example, these logs record when users create VM instances or change Identity and Access Management permissions.

To view these logs, you must have the IAM role Logging/Logs Viewer or Project/Viewer.

***

## Q16
```
For this question, refer to the Dress4Win case study. 
You are responsible for the security of data stored in Cloud Storage for your company, Dress4Win. 
You have already created a set of Google Groups and assigned the appropriate users to those groups. 
You should use Google best practices and implement the simplest design to meet the requirements.
Considering Dress4Win's business and technical requirements, what should you do?

A. Assign custom IAM roles to the Google Groups you created in order to enforce security requirements. Encrypt data with a customer-supplied encryption key when storing files in Cloud Storage.
B. Assign custom IAM roles to the Google Groups you created in order to enforce security requirements. Enable default storage encryption before storing files in Cloud Storage.
C. Assign predefined IAM roles to the Google Groups you created in order to enforce security requirements. Utilize Google's default encryption at rest when storing files in Cloud Storage.
D. Assign predefined IAM roles to the Google Groups you created in order to enforce security requirements. Ensure that the default Cloud KMS key is set before storing files in Cloud Storage.
```

### Feedback
* Correct Answer: C
* Compare: A

### References
* https://cloud.google.com/iam/docs/using-iam-securely

***

## Q17
```
For this question, refer to the Dress4Win case study. 
You want to ensure that your on-premises architecture meets business requirements before you migrate your solution.
What change in the on-premises architecture should you make?

A. Replace RabbitMQ with Google Pub/Sub.
B. Downgrade MySQL to v5.7, which is supported by Cloud SQL for MySQL.
C. Resize compute resources to match predefined Compute Engine machine types.
D. Containerize the micro services and host them in Google Kubernetes Engine.
```

### Feedback
* Correct Answer: D

### References
* Business Requirements: Improve business agility and speed of innovation through rapid provisioning of new resources. Analyze and optimize architecture for performance in the cloud.

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 