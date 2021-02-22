# Linux Academy

## Links
* https://acloudguru.com/course/google-cloud-certified-professional-cloud-architect-la?utm_source=legacyla&utm_medium=redirect&utm_campaign=one_platform

***

## Q1
```
For this question, refer to the Dress4Win case study. (https://goo.gl/6hwzeD) 
Which of the following options would you recommend to connect Dress4Win’s data center to GCP for a hybrid cloud production environment?


A. Dedicated Interconnect connection to one region and Cloud Router to connect to others

B. OpenVPN connections to at least two regions

C. Cloud VPN connection to one region and Cloud Router to connect to others

D. IPSec over Dedicated Interconnect connections to at least two regions
```

### Feedback
* Correct Answer: D

### References
* Cloud Router is only for communicating routing information between GCP-based networks and on-prem ones, so it doesn’t offer the “multiple private connections” that Dress4Win requires.  One could use Cloud VPN or OpenVPN to secure connections, but for high-volume private connections, it makes sense to use Dedicated Interconnect and ensure that all communication is secured via IPSec.  To guarantee high availability, you might want to build in even more redundancy than these options offer, but this is the best response available.

***

## Q2
```
Your new client has advised you that their organization falls within the scope of HIPAA. 
What can you infer about their information systems?


A. They will also need to pass a SOX audit.

B. Their system deals with medical information.

C. They handle money-linked information.

D. Their customers located in the EU may require them to delete their user data and provide evidence of such.
```

### Feedback
* Correct Answer: B

### References
* SOX stands for Sarbanes Oxley and is US regulation governing financial reporting for publicly-traded companies.  HIPAA--the Health Insurance Portability and Accountability Act of 1996--is US regulation aimed at safeguarding individuals' (i.e. patients’) health information.  PCI is the Payment Card Industry, and they have Data Security Standards (DSS) that must be adhered to by systems handling payment information of any of their member brands (which include Visa, Mastercard, and several others)

***

## Q3
```
You need to ensure low-latency global access to data stored in a regional GCS bucket. 
Data access is generally clustered on a few objects but otherwise relatively low. 
What should you do to address the latency concerns?

A. Change the storage class to multi-regional.

B. Use Google’s Cloud CDN.

C. Use a global Cloud Spanner instance.

D. Use Premium Tier routing and Cloud Functions to accelerate access at the edges.

E. Migrate the data to a new multi-regional GCS bucket.

F. Use global BigTable storage.

G. Do nothing.
```

### Feedback
* Correct Answer: B

### References
* Cloud Functions cannot be used to affect GCS data access, so that option is simply wrong. BigTable does not have any “global” mode, so that option is wrong, too. Cloud Spanner is not a good replacement for GCS data: the data use cases are different enough that we can assume it would probably not be a good fit. You cannot change a bucket’s location after it has been created--not via the storage class nor any other way; you would have to migrate the data to a new bucket. Google’s Cloud CDN is very easy to turn on, but it does only work for data that comes from within GCP and only if the objects are being accessed frequently enough. Thankfully, both of these are the case, with the scenario in the question, so Cloud CDN should be a great fit.

***

## Q4
```
You are lifting and shifting into GCP a system that uses a subnet-based security model. 
It has frontend, app, and data tiers and will be deployed in three regions. 
How many subnets will you need?

A. Two

B. One

C. Nine

D. Three

E. Six

F. Four
```

### Feedback
* Correct Answer: C

### References
* A single subnet spans and can be used across all zones in a single region, but you will need different subnets in different regions. Also, to implement subnet-level network security, you need to separate each tier into its own subnet. In this case, you have three tiers which will each need their own subnet in each of the three regions in which you will deploy this system.

***

## Q5
```
Your development team needs to evaluate the behaviour of a new version of your application
 for approximately two hours before committing to making it available to all users. 
Which of the following strategies will you suggest?(Choose 2)

A. Rolling

B. Flex downtime

C. A/B

D. Blue-Green

E. Red-Black

F. Split testing

G. Canary
```

### Feedback
* Correct Answer: AG

### References
* 

***

## Q6
```
Your client is a Scandinavian manufacturing company and they have informed you that they will be pausing all normal business activities during a five-week summer holiday period. They normally employ thousands of workers who constantly connect to their internal systems for day-to-day manufacturing data such as blueprints and machine imaging, but during this period the few on-site staff will primarily be re-tooling the factory for the next year’s production runs and will not be performing any manufacturing tasks that need to access these cloud-based systems. When the bulk of the staff return, they will primarily work on the new models but may spend about 20% of their time working with models from previous years. The company has asked you to reduce their GCP costs during this time, so which of the following options will you suggest?

A. None of these options is a good suggestion.

B. Change the storage class of data stored in Cloud Storage to Coldline.

C. Move data stored in Cloud Storage to a Coldline bucket during the closure and migrate it back when they reopen.

D. Change the storage class of data stored in Cloud Storage to Nearline.

E. Change the storage class of data stored in Cloud Storage to Regional.
```

### Feedback
* Correct Answer: D

### References
* 

***

## Q7
```
You have been tasked with setting up a system to comply with corporate standards for redacting sensitive information from support call logs. 
Which of the following is your best choice for this project?

A. Cloud DLP

B. Security Key Enforcement

C. Cloud KMS

D. Cloud IAM

E. Cloud SCC

F. Binary Authorization
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q8
```
For this question, refer to the Mountkirk Games case study (http://bit.ly/2RFPBMz). 
Mountkirk Games is trialing a completely new game in a single geographical area, with the trial running only while Mountkirk staff are in the office. For this game, players will compete for thirteen minute synchronized head-to-head matches via peer-to-peer,
 and will then wait for two minutes in a lobby while the backend servers collect and aggregate the results for their last game. 
Which option meets their stated requirements and will be most efficient for this trial?

A. Host the backend API on Cloud Functions and let it autoscale to handle the demand.

B. Host the backend API on AppEngine Flex and let it autoscale to handle the demand.

C. Host the backend API on Cloud Run and let it autoscale to handle the demand.

D. Host the backend API on Compute Engine and let it autoscale to handle the demand.

E. Host the backend API on AppEngine Standard and let it autoscale to handle the demand.
```

### Feedback
* Correct Answer: D

### References
* Their stated requirement to run their backend platforms on a “hardened Linux Distro” rather limits their options to Compute Engine.  You might try to argue the “hardened-ness” of some container-based setup, but I don’t think that’s what they meant.

***

## Q9
```
For this question, refer to the Mountkirk Games case study (http://bit.ly/2RFPBMz).  
Which of the following would be the best option to use in Mountkirk’s game analytics platform?

A. Cloud Storage, Cloud Dataproc, Cloud Dataflow, BigQuery

B. Cloud Pub/Sub, Cloud Storage, Cloud Dataflow, BigQuery

C. Cloud Pub/Sub, Persistent Disk, Cloud Dataflow, BigQuery

D. Cloud Pub/Sub, Persistent Disk, Cloud Dataflow, Bigtable

E. Cloud Storage, Cloud Dataprep, Cloud Dataproc, Bigtable
```

### Feedback
* Correct Answer: B

### References
* 

***

## Q10
```
Your team runs a service with an SLO to achieve p90 latency of 200ms.  
This month, your service achieved p95 latency of 250ms. What will happen now?

A. There is not enough information to make a determination.

B. There is no impact on payments.

C. The next month’s SLA will be increased.

D. You will have to pay your client(s).

E. The next month’s SLO will be reduced.

F. Your client(s) will have to pay you extra.
```

### Feedback
* Correct Answer: B

### References
* It would be highly unusual for clients to have to pay extra, even if the service performs better than agreed by the SLA.  SLAs generally set out penalties (i.e. you pay the client) for below-standard performance. While SLAs are external-facing, SLOs are internal-facing and do not generally relate to performance penalties.  Neither SLAs nor SLOs are adaptively changed just because of one month’s performance; such changes would have to happen through rather different processes. A p99 metric is a tougher measure than p95, and p95 is tougher than p90--so meeting the tougher measure would surpass a required SLA, but meeting a weaker measure would not give enough information to say. 

***

## Q11
```
For this question, refer to the Mountkirk Games case study (http://bit.ly/2RFPBMz). 
Mountkirk Games is trialing a completely new game in a single geographical area. 
For this game, players will compete for thirty minute synchronized head-to-head matches via peer-to-peer,
 and will then see tabulated results from their second-to-last game. 
The backend servers collect and aggregate the results continually. 
Which option meets their stated requirements and will be most efficient for this trial?

A. Host the backend API on Cloud Functions and let it autoscale to handle the demand.

B. Host the backend API on Compute Engine and let it autoscale to handle the demand.

C. Host the backend API on AppEngine Flex and let it autoscale to handle the demand.

D. Host the backend API on AppEngine Standard and let it autoscale to handle the demand.

E. Host the backend API on Cloud Run and let it autoscale to handle the demand.
```

### Feedback
* Correct Answer: D

### References
* 

***

## Q12
```
You have been tasked with setting up a system to manage cryptographic keys in a secure and auditable way. 
Which of the following is your best choice for this project?

A. Cloud DLP

B. Cloud IAM

C. Security Key Enforcement

D. Hashicorp Vault

E. Binary Authorization

F. Cloud SCC
```

### Feedback
* Correct Answer: D

### References
* 

***

## Q13
```
For this question, refer to the Dress4Win case study. (https://goo.gl/6hwzeD) 
Once Dress4Win has completed their initial lift and shift cloud migration and cut over for prod,
 what would be a good replacement for their Hadoop/Spark servers?

A. GKE cluster

B. GCE managed instance group

C. Cloud Dataproc

D. Cloud Dataflow
```

### Feedback
* Correct Answer: C

### References
* 
***

## Q14
```
You are advising your development team on how they might set up a change pipeline. 
What should you suggest to them? (Choose 3)

A. Trigger a Cloud Build from GitHub

B. Use a GitHub status check to ensure the pull request has been properly uploaded

C. Run Jenkins in a Cloud Function to deploy the change to staging

D. Upload the changes to GitHub via SFTP

E. Deploy the change to staging from Cloud Build

F. Create a pull request for the proposed change
```

### Feedback
* Correct Answer: AEF

### References
* 

***

## Q15
```
You are lifting and shifting into GCP a system that uses a subnet-based security model. 
It has frontend and backend tiers and will be deployed across three zones. 
How many subnets will you need?

A. One

B. Two

C. Six

D. Four

E. Nine

F. Three
```

### Feedback
* Correct Answer: B

### References
* 

***

## Q16
```
You need a place to store images before deploying them to AppEngine Flex. 
Which of the following options will you choose?

A. Persistent Disk

B. Code Build

C. Nearline

D. Container Registry

E. Cloud Source Repositories

F. Cloud Filestore

G. Cloud Storage

H. Compute Engine
```

### Feedback
* Correct Answer: D

### References
* 

***

## Q17
```
It is Saturday morning and you have been alerted to a serious issue in production that is both reducing availability to 95% and corrupting some data. Your monitoring tools noticed the issue 5 minutes ago and it was just escalated to you because the on-call tech in line before you did not respond to the page. 
Your system has an RPO of 10 minutes and an RTO of 120 minutes, with an SLA of 90% uptime. 
What should you do first?

A. Investigate the cause of the issue

B. Revert the system to the state it was in on Friday morning

C. Take the system offline

D. Escalate the decision to the business manager responsible for the SLA
```

### Feedback
* Correct Answer: C

### References
* The data corruption is your primary concern, as your Recovery Point Objective allows only 10 minutes of data loss and you may already have lost 5. (The data corruption means that you may well need to roll back the data to before that started happening.) It might seem crazy, but you should as quickly as possible stop the system so that you do not lose any more data. It would almost certainly take more time than you have left in your RPO to properly investigate and address the issue, but you should then do that _next_, during the disaster response clock set by your Recovery Time Objective. Escalating the issue to a business manager doesn't make any sense. And neither does it make sense to knee-jerk revert the system to an earlier state unless you have some good indication that doing so will address the issue. Plus, we'd better assume that "revert the system" refers only to the deployment and not the data, because rolling the data back that far would definitely violate the RPO.

***

## Q18
```
For this question, refer to the Mountkirk Games case study (http://bit.ly/2RFPBMz). 
Which of the following would be the best fitting Compute option to use in Mountkirk’s game backend platform?

A. Multiple GCE managed instance groups

B. One GKE cluster

C. One GCE managed instance group

D. Multiple GKE clusters
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q19
```
Your company has decided to migrate your AWS DynamoDB database to a multi-regional Cloud Spanner instance
 and you are designing the system to transfer and load all the data to synchronize the DBs and eventually allow for a quick cut-over. 
A member of your team has some previous experience working with Apache Hadoop. 
Which of the following options will you choose for the initial data import?

A. The DynamoDB table data is captured by Cloud Pub/Sub and written to Cloud Dataproc for processing into a Spanner-compatible format.

B. The DynamoDB table data is captured by DynamoDB Streams.  A Lambda function triggered by the stream writes the data to Cloud Pub/Sub.  Cloud Dataflow processes the data from Cloud Pub/Sub and writes it to Cloud Spanner.

C. The DynamoDB table is scanned by a GCE instance and written to a Cloud Storage bucket.  Cloud Dataproc processes the data from Cloud Storage and writes it to Cloud Spanner.

D. The DynamoDB table is scanned by an EC2 instance and written to an S3 bucket.  Storage Transfer Service moves the data from S3 to a Cloud Storage bucket. Cloud Dataflow processes the data from Cloud Storage and writes it to Cloud Spanner.
```

### Feedback
* Correct Answer: D

### References
* The same data processing will have to happen for both the initial (batch) data load and the incremental (streamed) data changes that follow it.  So if the solution built to handle the initial batch doesn't also work for the stream that follows it, then the processing code would have to be written twice.  A Professional Cloud Architect should recognize this project-level issue and not over-focus on the (batch) portion called out in this particular question. This is why you don’t want to choose Cloud Dataproc.  Instead, Cloud Dataflow will handle both the initial batch load and also the subsequent streamed data. The fact that someone on your team has previous Hadoop experience is not a good enough reason to choose Cloud Dataproc; that’s a red herring.  The DynamoDB streams option would be great for the db synchronization that follows, but it can’t handle the initial data load because DynamoDB Streams only fire for data changes. The option purporting to connect Cloud Pub/Sub directly to the DynamoDB table won’t work because there is no such functionality

***

## Q20
```
You are designing an in-office application for your coworkers to submit both real and doctored screenshots of your application as a competition to see who can tell what is real. 
Which of the following options would be a good way to manage the processing of incoming images?

A. Add the Firebase Cloud Storage API to your underutilized staging project and use that to both accept incoming images and process them.

B. Make a new project, turn on Cloud Pub/Sub, and send images to a program running on the underutilized GKE cluster in your staging environment.

C. Make a new project, and use Cloud Storage for Firebase to accept incoming images. Process the images using Cloud Functions.

D. Create a new project, and launch very small GKE cluster to accept, process, and store incoming images.
```

### Feedback
* Correct Answer: 

### References
* 

***

## Q21
```
For this question, refer to the Dress4Win case study. (https://goo.gl/6hwzeD) 
Which of the following options are most likely to match their needs to coordinate their deployments? (Choose 2)

A. Terraform

B. Puppet

C. Cloud Deployment Manager

D. Ansible

E. Cloud Build

F. Cloud Launcher

G. Jenkins
```

### Feedback
* Correct Answer: CF

### References
* 

***

## Q22
```
Your team runs a service with an SLA to achieve p99 latency of 250ms. 
This month, your service achieved p95 latency of 200ms. What will happen now?

A. Your client(s) will have to pay you extra.

B. There is not enough information to make a determination.

C. The next month’s SLO will be reduced.

D. There is no impact on payments.

E. The next month’s SLA will be increased.

F. You will have to pay your client(s).
```

### Feedback
* Correct Answer: B

### References
* 


***

## Q23
```
Your client is a Scandinavian manufacturing company and they have informed you that they will be pausing all normal business activities during a five-week summer holiday period. 
They normally employ thousands of workers who constantly connect to their internal systems for day-to-day manufacturing data such as blueprints and machine imaging, but during this period the few on-site staff will primarily be re-tooling the factory for the next year’s production runs and will not be performing any manufacturing tasks that need to access these cloud-based systems. 
When the bulk of the staff return, they will primarily work on the new models but may spend about 20% of their time working with models from previous years. 
The company has asked you to reduce their GCP costs during this time, so which of the following options will you suggest?

A. None of these options is a good suggestion.

B. Delete all Cloud Functions and recreate them when work starts back up.

C. Disable all Cloud Functions via the command line and re-enable them when work starts back up.

D. Pause all Cloud Functions via the UI and unpause them when work starts back up.

E. Convert all Cloud Functions to run as App Engine Standard applications during the break.
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q24
```
Your new client has advised you that their organization deals with GDPR. 
What can you infer about their information systems?

A. Their system deals with medical information.

B. They handle money-linked information.

C. Their customers located in the EU may require them to delete their user data and provide evidence of such.

D. They will also need to pass a SOX audit.
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q25
```
For this question, refer to the Mountkirk Games case study (http://bit.ly/2RFPBMz). 
Mountkirk Games is spinning off a skunkworks team to run independently from their main team and integrate certain experimental features into their main game overlays. 
What product should this team investigate to accelerate their work?

A. Cloud Pub/Sub

B. Kubernetes Engine

C. Firebase

D. Cloud Dataflow
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q26
```
You need a place to produce images before deploying them to AppEngine Flex. 
Which of the following options will you choose?

A. Compute Engine

B. Nearline

C. Cloud Storage

D. Persistent Disk

E. Container Registry

F. Cloud Build

G. Cloud Source Repositories

H. Cloud Filestore
```

### Feedback
* Correct Answer: F

### References
* There are several different kinds of “images” that you might need to consider--maybe they are normal picture-image files, maybe they are Docker container images, maybe VM or disk images, or maybe something else.  In this question, “deploying [these images] to AppEngine Flex” lets us know that we are dealing with Docker container images, and thus although they would likely be stored in the Container Registry, after being built, this question asks us where that building might happen, which is Cloud Build.  Cloud Build, which used to be called Container Builder, is ideal for building container images--though it can also be used to build almost any artifacts, really. You could also do this on Compute Engine, but that option requires much more work to manage and is therefore worse. 

***

## Q27
```
For this question, refer to the Dress4Win case study. (https://goo.gl/6hwzeD) 
Once Dress4Win has completed their initial cloud migration and cut over for prod,
 what would be a good platform on which they could reimplement their data analysis system?

A. GCE managed instance group

B. Cloud Dataflow

C. Cloud Dataproc

D. GKE cluster
```

### Feedback
* Correct Answer: B

### References
* 

***

## Q28
```
You need to ensure low-latency global access to data stored in a regional GCS bucket. 
Data access is uniform across many objects and relatively low. 
What should you do to address the latency concerns?

A. Migrate the data to a new multi-regional GCS bucket.

B. Use a global Cloud Spanner instance.

C. Use Google’s Cloud CDN.

D. Change the storage class to multi-regional.

E. Use global BigTable storage.

F. Use Premium Tier routing and Cloud Functions to accelerate access at the edges.
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q29
```
Your CTO is going into budget meetings with the board, next month, and has asked you to draw up plans to optimize your GCP-based systems for opex. Which of the following options will you prioritize in your proposal?(Choose 2)

A. Managed instance group autoscaling

B. Object lifecycle management

C. BigQuery Slots

D. Pub/Sub topic centralization

E. Sustained use discounts

F. Committed use discounts
```

### Feedback
* Correct Answer: AB

### References
* 

***

## Q30
```
Which of the following groups of products are the MOST likely to be used together in a single system? (Choose 3)

A. AppEngine Flexible

B. BigQuery

C. Cloud Dataprep

D. Cloud Build

E. Cloud Functions

F. AppEngine Standard

G. Container Registry
```

### Feedback
* Correct Answer: ADG

### References
* 

***

## Q31
```
Which of the following system components is most likely to experience scaling issues related to very large sales promotions such as Black Friday?

A. Nginx running on GKE cluster

B. Cloud SQL instance for user info

C. Persistent Disk for application servers

D. Jenkins running on an n1-standard-8 instance

E. Cron server running on an n1-standard-2 instance
```

### Feedback
* Correct Answer: B

### References
* Black Friday is a yearly event that results in huge sales volumes for US retailers.  Customers frequently overwhelm systems that were not built to handle so much load. Jenkins is used for CI/CD systems, and development activity does not scale on Black Friday.  (Actually, it’s generally a bad idea to be adding risk so close to such an event, so development will often impose a freeze before Black Friday.) Cron servers are also not generally impacted by customer load levels, as they are often overpowered for the mostly-constant housekeeping tasks they do.  (This could still be an opportunity to offload this to Cloud Tasks, though.) Nginx would be used to handle the incoming connections from users, so this would definitely see the increased load, but the GKE cluster is likely set up to scale to handle it. The application servers would also see increased load, but they would likely also be scaling out (horizontally) to handle the load--but since each server would have its own persistent disk attached, the load on each persistent disk is likely to remain normal.  Cloud SQL is a managed service that can definitely offload a lot of work from system builders/maintainers to Google, but Cloud SQL instances do not scale horizontally nor automatically. 

***

## Q32
```
For this question, refer to the Dress4Win case study. (https://goo.gl/6hwzeD) 
Which of the following represents the best managed options for Dress4Win’s initial and longer-term migration of their VM images?

A. Custom Images, Public Images

B. Cloud Storage, Container Registry

C. Container Registry, Container Registry

D. Cloud Storage, Premium Images

E. Custom Images, Cloud Storage
```

### Feedback
* Correct Answer: A

### References
* Cloud Storage and Container Registry are not places where you can store runnable GCE images, so those options are wrong.  Rather, GCE images are managed within Compute Engine, itself. The only option left is to have Dress4Win start out with custom GCE images--which might well be the case if they have specially-built images.  The second half of the correct answer proposes that they will later use public VM images instead of private ones. This doesn’t mean that they would make their custom images public, but rather implies that they would migrate from using custom-configured machines to standardly-available ones that configure themselves when they launch.  There are pros and cons (especially in scaling speed), but using standard OS images would represent rather less customization that Dress4Win would have to manage.

***

## Q33
```
For this question, refer to the TerramEarth case study. (http://bit.ly/2PBwIaC) 
Which of the following options would be the most straightforward replacement for their data warehouse?

A. Cloud SQL Second Generation

B. GKE

C. Cloud SQL First Generation

D. BigQuery

E. There's not enough information to say
```

### Feedback
* Correct Answer: A

### References
* BigQuery can be a great replacement for data warehouses, but it may require substantial migration work.
* Cloud SQL first generation is no longer available, so this option can be eliminated right away. Cloud SQL second generation can handle their database size, so it is definitely an interesting option. Installing a database on GKE is a non-trivial and relatively-high-friction option, so we can eliminate it as worse (much less straightforward) than the Cloud SQL 2nd gen option. BigQuery can be a great replacement for data warehouses, but that may well not be a drop-in replacement (like Cloud SQL Postgres would be) and could require rather more migration work.

***

## Q34
```
For this question, refer to the Dress4Win case study. (https://goo.gl/6hwzeD) 
Once Dress4Win has completed their initial cloud migration as described in the case study,
 which option would represent the least disruptive way to migrate their production environment to GCP?

A. Apply the strangler pattern to their applications and reimplement one piece at a time in the cloud

B. Lift and shift all servers at one time

C. Enact their disaster recovery plan and fail over

D. Set up cloud-based load balancing then divert traffic from the DC to the cloud system

E. Lift and shift one application at a time

F. Lift and shift one server at a time
```

### Feedback
* Correct Answer: D

### References
* 

***

## Q35
```
Your team runs a service with an SLA to achieve p90 latency of 200ms.  
This month, your service achieved p95 latency of 250ms. What will happen now?

A. There is not enough information to make a determination.

B. The next month’s SLO will be reduced.

C. There is no impact on payments.

D. You will have to pay your client(s).

E. The next month’s SLA will be increased.

F. Your client(s) will have to pay you extra.
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q36
```
You are lifting and shifting into GCP a system that uses a subnet-based security model. 
It has frontend and backend tiers and will be deployed in three regions. How many subnets will you need?

A. Four

B. Two

C. Six

D. Three

E. Nine

F. One
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q37
```
For this question, refer to the Mountkirk Games case study (http://bit.ly/2RFPBMz). 
Which of the following would be the best options to accept incoming information for Mountkirk’s game backend platform?

A. Multiple Regional HTTPS Load Balancers

B. One Regional HTTPS Load Balancer

C. Multiple Regional Pub/Subs

D. Global Pub/Sub

E. One Regional Pub/Sub

F. Global HTTPS Load Balancer
```

### Feedback
* Correct Answer: D

### References
* Because of Mountkirk’s requirements for a “global footprint” to “reduce latency”, we should go with a global option.  (And besides, Pub/Sub doesn’t come in a “regional” variant.) And because of their requirement that “As the system scales, ensure that data is not lost due to processing backlogs”, we would choose Pub/Sub--which buffers data when there is a processing backlog--over plain load balancing.  And since there’s no need to add the complexity of separating Pub/Sub usage into regions, we prefer the option to use one global topic.

***

## Q38
```
Your client is a Scandinavian manufacturing company and they have informed you that they will be pausing all normal business activities during a five-week summer holiday period. They normally employ thousands of workers who constantly connect to their internal systems for day-to-day manufacturing data such as blueprints and machine imaging, but during this period the few on-site staff will primarily be re-tooling the factory for the next year’s production runs and will not be performing any manufacturing tasks that need to access these cloud-based systems. When the bulk of the staff return, they will primarily work on the new models but may spend about 20% of their time working with models from previous years. The company has asked you to reduce their GCP costs during this time, so which of the following options will you suggest?

A. Disable autoscaling on the GCE managed instance groups and set the group sizes to zero.

B. None of these options is a good suggestion.

C. Set the GCE managed instance groups to autoscale to a lower threshold during the break.

D. Disable the GCE managed instance templates during the break.

E. Delete the GCE managed instance groups and recreate them after the break.
```

### Feedback
* Correct Answer: A

### References
* 

***

## Q39
```
You have been tasked with setting up a system to comply with corporate standards for multi-factor authentication. 
Which of the following is your best choice for this project?

A. Hashicorp Vault

B. Cloud IAM

C. Security Key Enforcement

D. Cloud SCC

E. Cloud DLP

F. Binary Authorization
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q40
```
Your developers are working to expose a RESTful API for your company's physical dealer locations. 
Which of the following endpoints would you advise them to include in their design?

A. /getDealerLocations

B. /dealerLocations

C. /dealerLocations/get

D. /dealerLocations/list

E. Source and destination
```

### Feedback
* Correct Answer: B

### References
* 

***

## Q41
```
For this question, refer to the TerramEarth case study. (http://bit.ly/2PBwIaC) 
Which of the following options would be the least expensive replacement for their data warehouse?

A. BigQuery

B. GKE

C. Cloud SQL First Generation

D. There's not enough information to say

E. Cloud SQL Second Generation
```

### Feedback
* Correct Answer: D

### References
* There is not enough information about their usage patterns to determine if this would be the least expensive replacement for their existing data warehouse solution

You can't really know which option would be least expensive because you don't know enough about their usage patterns. If they barely use it at all, then a serverless offering like BigQuery will be super-cheap (maybe even free?!). But if they perpetually overload their existing data warehouse system and have 100% utilization, then the glacier-slow responses they would (eventually) get from this underpowered system could well cost much less than BigQuery--which would effortlessly scale to handle the actual load. The same goes for the GKE option: there's just not enough info to properly compare.

***

## Q42
```
For this question, refer to the TerramEarth case study. (http://bit.ly/2PBwIaC) 
TerramEarth wants to integrate their systems in their existing DC with new ones running on GCP, to communicate via RFC1918 addresses. 
They believe they will need this link to support up to 1 Gbps of bandwidth. 
Which of the following options should you recommend?

A. Configure Cloud Pub/Sub with BGP and have it broker the communication, so you only pay for usage

B. Set up a system for RFC1149 datagrams to exchange information between the DC and the GCP VPC, to ensure RFC compliance

C. Use Direct Connect from the DC to us-east1, for robustness

D. To ensure low latency, set up Cloud VPN to connect from the DC to us-west1

E. For scalability, install Cloud Interconnect on a Managed Instance Group located in us-west2
```

### Feedback
* Correct Answer: D

### References
* 

***

## Q43
```
For this question, refer to the Dress4Win case study. (https://goo.gl/6hwzeD) 
How would you recommend Dress4Win address their capacity and utilization concerns?

A. Run cron jobs on their application servers to scale down at night and up in the morning

B. Run automated jobs in Cloud Scheduler to scale down at night and up in the morning

C. Use Cloud Load Balancing to balance the traffic highs and lows

D. Provision enough servers to handle trough load and offload to Cloud Functions for higher demand

E. Configure the autoscaling thresholds to follow changing load

F. Provision enough servers to handle peak load and sell back excess on-demand capacity to the marketplace
```

### Feedback
* Correct Answer: E

### References
* 

***

## Q44
```
Which of the following are not processes or practices that you would associate with DevOps?(Choose 2)

A. Obfuscate the code

B. Raven-test the candidate

C. Only one of the other options is made up

D. Do a canary deploy

E. Run the code in your cardinal environment
```

### Feedback
* Correct Answer: BE

### References
* Testing your understanding of development and operations in DevOps. In particular, you need to know that a canary deploy is a real thing and it can be very useful to identify problems with a new change you're making before it is fully rolled out to and therefore impacts everyone. You should also understand that "obfuscating" code is a real part of a release process that seeks to protect an organization's source code from theft (by making it unreadable by humans) and usually happens in combination with "minification" (which improves the speed of downloading and interpreting/running the code). On the other hand, "raven-testing" isn't a thing, and neither is a "cardinal environment". Those bird references are just homages to canary deployments.

***

## Q45
```
Which of the following groups of products are the LEAST likely to be used together in a single production system?

A. Cloud Build, Container Registry, GKE

B. Compute Engine, Persistent Disk, Cloud Filestore

C. Cloud Functions, AppEngine Standard, Cloud Filestore

D. Cloud Dataprep, BigQuery, Data Studio

E. Cloud Pub/Sub, Cloud Dataflow, BigQuery
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q46
```
Which of the following commands is most likely to appear in an instance shutdown script?

A. gcloud compute instances create --zone--machine-type=f1-micro newvm

B. gcloud compute ssh ${instance_id}

C. gsutil cp -r logs/* gs://${project_id}-logs/${instance_id}/

D. gcloud compute instances create --zone--machine-type=n1-highmem-16 newvm

E. gsutil cp -r gs://${project_id}-setup ./install

F. gsutil mb -l asia gs://${project_id}-logs

G. gcloud compute instances delete ${instance_id}
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q47
```
You are responsible for a health organization system that integrates with vendor APIs. 
You are working to meet HIPAA requirements and wondering what you can do to support this. 
Which of the following approaches should you pursue?

A. Make a separate App Engine instance for historical data from the one for current data

B. None of the listed options will help

C. Create two projects for systems with different scopes of information

D. Ensure that the GKE cluster running internal-facing services is separate from the cluster running external services

E. Use cross-project IAM access to client accounts
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q48
```
You have been told to use agile methodologies and processes for your upcoming project, despite no members of your team having any experience with them, before. 
Which of the following should you research and consider implementing? (Choose 2)

A. Only one of the other responses is correct

B. Waterfall

C. Kanban

D. Scrumfall

E. Extreme programming
```

### Feedback
* Correct Answer: CE

### References
* 

***

## Q49
```
You need to ensure low-latency global access to data stored in a regional GCS bucket. 
Data access is uniform across many objects and relatively high. What should you do to address the latency concerns?

A. Use Premium Tier routing and Cloud Functions to accelerate access at the edges.

B. Change the storage class to multi-regional.

C. Use Google’s Cloud CDN.

D. Do nothing.

E. Migrate the data to a new multi-regional GCS bucket.

F. Use a global Cloud Spanner instance.

G. Use global BigTable storage.
```

### Feedback
* Correct Answer: C

### References
* 

***

## Q50
```
You are advising your development team on tools they might use for source control. 
Which should you suggest they look into?(Choose 2)

A. Graphite

B. Git

C. Selenium

D. Mercurial

E. JUnit

F. GoldenX
```

### Feedback
* Correct Answer: BD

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