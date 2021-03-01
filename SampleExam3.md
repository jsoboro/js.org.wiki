# Topic 9

## Links
* https://www.examtopics.com/exams/google/professional-cloud-architect/view/46/

***

## Q1
```
Which of the following services provides real-time messaging?

A. Cloud Pub/Sub
B. Big Query
C. App Engine
D. Datastore
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/pubsub/

***

## Q2
```
Which of the following tasks would Nearline Storage be well suited for?

A. A mounted Linux file system
B. Image assets for a high traffic website
C. Frequently read files
D. Infrequently read data backups
```

### Feedback
* Correct Answer: D

### References
* Nearline Storage: "Data you do not expect to access frequently (i.e., no more than once per month). Ideal for back-up and serving long-tail multimedia content."
  * https://cloud.google.com/storage/docs/storage-classes#comparison_of_storage_classes

***

## Q3
```
Which of the following products will allow you to administer your projects through a browser based command-line?

A. Cloud Datastore
B. Cloud Command-line
C. Cloud Terminal
D. Cloud Shell
```

### Feedback
* Correct Answer: D

### References
* Google Cloud Shell provides you with command-line access to your cloud resources directly from your browser. You can easily manage your projects and resources without having to install the Google Cloud SDK or other tools on your system. With Cloud Shell, the Cloud SDK gcloud command and other utilities you need are always available, up to date and fully authenticated when you need them.
  * https://cloud.google.com/shell/

***

## Q4
```
Cloud SQL is based on which database engine?

A. Microsoft SQL Server
B. MySQL
C. Oracle
D. Informix
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/sql/docs/features#differences

***

## Q5
```
Which of the following products will allow you to perform live debugging without stopping your application?

A. App Engine Active Debugger (AEAD)
B. Stackdriver Debugger
C. Code Inspector
D. Pause IT
```

### Feedback
* Correct Answer: B

### References
* Stackdriver Debugger is a feature of Google Cloud Platform that lets you inspect the state of a Java, Python, or Go application, at any code location, without stopping or slowing down the running app. Stackdriver Debugger makes it easier to view the application state without adding logging statements.
  * Reference: https://cloud.google.com/debugger/docs/

***

## Q6
```
Which of these options is not a valid Cloud Storage class?

A. Glacier Storage
B. Nearline Storage
C. Coldline Storage
D. Regional Storage
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/storage/docs/storage-classes

***

## Q7
```
Regarding Cloud Storage, which option allows any user to access to a Cloud Storage resource for a limited time, using a specific URL?

A. Open Buckets
B. Temporary Resources
C. Signed URLs
D. Temporary URLs
```

### Feedback
* Correct Answer: C

### References
* Signed URLs provide a way to give time-limited read or write access to anyone in possession of the URL, regardless of whether they have a Google account. In some scenarios, you might not want to require your users to have a Google account in order to access Cloud Storage, but you still want to control access using your application-specific logic. The typical way to address this use case is to provide a signed URL to a user, which gives the user read, write, or delete access to that resource for a limited time. Anyone who knows the URL can access the resource until the URL expires. You specify the expiration time in the query string to be signed.
  * Reference: https://cloud.google.com/storage/docs/access-control/signed-urls

***

## Q8
```
Of the options given, which is a NoSQL database?

A. Cloud Datastore
B. Cloud SQL
C. All of the given options
D. Cloud Storage
```

### Feedback
* Correct Answer: A

### References
* Google Cloud Datastore is a NoSQL document database built for automatic scaling, high performance, and ease of application development. Cloud Datastore features include:
  * https://cloud.google.com/appengine/docs/python/datastore/

***

## Q9
```
Container Engine allows orchastration of what type of containers?

A. Blue Whale
B. LXC
C. BSD Jails
D. Docker
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/container-engine/

***

## Q10
```
Regarding Cloud IAM, what type of role(s) are available?

A. Basic roles and Compiled roles
B. Primitive roles and Predefined roles
C. Simple roles
D. Basic roles and Curated roles
```

### Feedback
* Correct Answer: B

### References
* Prior to Cloud IAM, you could only grant Owner, Editor, or Viewer roles to users. A wide range of services and resources now surface additional IAM roles out of the box. For example, the Cloud Pub/Sub service exposes Publisher and Subscriber roles in addition to the Owner, Editor, and Viewer roles.
* There are two kinds of roles in Cloud IAM:
  * Primitive roles: The roles historically available in the Google Cloud Platform Console will continue to work. These are the Owner, Editor, and Viewer roles.
  * Predefined roles: Predefined roles are the new IAM roles that give finer-grained access control than the primitive roles. For example, the curated role Publisher provides access to only publish messages to a Pub/Sub topic.
* https://cloud.google.com/iam/docs/overview

***

## Q11
```
Which of the following products will allow you to host a static website?

A. Cloud SDK
B. Cloud Endpoints
C. Cloud Storage
D. Cloud Datastore
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/storage/docs/static-website

***

## Q12
```
Container Engine is built on which open source system?

A. Swarm
B. Kubernetes
C. Docker Orchastrate
D. Mesos
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/container-engine/

***

## Q13
```
Cloud Source Repositories provide a hosted version of which version control system?

A. Git
B. RCS
C. SVN
D. Mercurial
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/source-repositories/docs/

***

## Q14
```
Which of the following is an analytics data warehouse?

A. Cloud SQL
B. Big Query
C. Datastore
D. Cloud Storage
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/bigquery/

***

## Q15
```
Which service offers the ability to create and run virtual machines?

A. Google Virtualization Engine
B. Compute Containers
C. VM Engine
D. Compute Engine
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/compute/

***

## Q16
```
Which of the following is not helpful for mitigating the impact of an unexpected failure or reboot?

A. Use persistent disks
B. Configure tags and labels
C. Use startup scripts to re-configure the system as needed
D. Back up your data
```

### Feedback
* Correct Answer: B

### References
* At some point in time, you will experience an unexpected single instance failure and reboot. Unlike unexpected single instance failures, your instance fails and is automatically rebooted by the Google Compute Engine service. To help mitigate these events, back up your data, use persistent disks, and use startup scripts to quickly re-configure software.
  * https://cloud.google.com/compute/docs/tutorials/robustsystems

***

## Q17
```
Single sign-on (SSO) with G Suite is based on _____?

A. SAML2
B. JWT
C. Service accounts
D. JSON
```

### Feedback
* Correct Answer: A

### References
* SSO is available for G Suite Basic, G Suite Business, and G Suite for Education. It enables users to access all of their enterprise cloud applicationsincluding administrators signing in to the Admin consoleby signing in one time for all services. If a user tries to sign in to the Admin console or another Google service when SSO is set up, they are redirected to the SSO sign-in page.
* Google provides a Security Assertion Markup Language (SAML)-based SSO API that you can use to integrate into your Lightweight Directory Access Protocol(LDAP), or other SSO system. LDAP is a networking protocol for querying and modifying directory services running over TCP/IP.
* https://support.google.com/a/answer/60224?hl=en

***

## Q18
```
Which tool allows you to sync data in your Google domain with Active Directory?

A. Google Cloud Directory Sync (GCDS)
B. Google Active Directory (GAD)
C. Google Domain Sync Service
D. Google LDAP Sync
```

### Feedback
* Correct Answer: A

### References
* With Google Cloud Directory Sync (GCDS), you can synchronize the data in your Google domain with your MicrosoftActive Directory or LDAP server. Your
Google users, groups, and shared contacts are synchronized to match the information in your LDAP server. The data in your LDAP directory server is never modified or compromised. GCDS is a secure tool that help you easily keep track of users and groups.
  * https://support.google.com/a/answer/106368?hl=en

***

## Q19
```
Regarding Cloud Storage: which of the following allows for time-limited access to buckets and objects without a Google account?

A. Signed URLs
B. gsutil
C. Single sign-on
D. Temporary Storage Accounts
```

### Feedback
* Correct Answer: A

### References
* https://cloud.google.com/storage/docs/access-control/signed-urls

***

## Q20
```
Which of the following is a virtual machine instance that can be terminated by Compute Engine without warning?

A. A preemptible VM
B. A shared-core VM
C. A high-cpu VM
D. A standard VM
```

### Feedback
* Correct Answer: A

### References
* A preemptible VM is an instance that you can create and run at a much lower price than normal instances. However, Compute Engine might terminate (preempt) these instances if it requires access to those resources for other tasks. Preemptible instances are excess Compute Engine capacity so their availability varies with usage.
* If your applications are fault-tolerant and can withstand possible instance preemptions, then preemptible instances can reduce your Compute Engine costs significantly. For example, batch processing jobs can run on preemptible instances. If some of those instances terminate during processing, the job slows but does not completely stop. Preemptible instances complete your batch processing tasks without placing additional workload on your existing instances, and without requiring you to pay full price for additional normal instances.
* https://cloud.google.com/compute/docs/instances/preemptible

***

## Q21
```
Regarding Compute Engine: What is a managed instance group?

A. A managed instance group combines existing instances of different configurations into one manageable group
B. A managed instance group uses an instance template to create identical instances
C. A managed instance group creates a firewall around instances
D. A managed instance group is a set of servers used exclusively for batch processing
```

### Feedback
* Correct Answer: B

### References
* A managed instance group uses an instance template to create identical instances. You control a managed instance group as a single entity. If you wanted to make changes to instances that are part of a managed instance group, you would apply the change to the whole instance group.
  * https://cloud.google.com/compute/docs/instance-groups/

***

## Q22
```
What type of firewall rule(s) does Google Cloud's networking support?

A. deny
B. allow, deny & filtered
C. allow
D. allow & deny
```

### Feedback
* Correct Answer: D

### References
* You can create firewall rules to allow or deny specific connections based on a combination of IP addresses, ports, and protocol.
  * https://cloud.google.com/compute/docs/networking

***

## Q23
```
How are subnetworks different than the legacy networks?

A. They're the same, only the branding is different
B. Each subnetwork controls the IP address range used for instances that are allocated to that subnetwork
C. With subnetworks IP address allocation occurs at the global network level
D. Legacy networks are the preferred way to create networks
```

### Feedback
* Correct Answer: B

### References
* Legacy (non-subnetwork) mode is the original approach for networks, where IP address allocation occurs at the global network level. This means the network address space spans across all regions. You can still create a legacy network, but subnetworks are the preferred approach and default behavior going forward.
* Subnet mode is the new form of networks in which your network is subdivided into regional subnetworks. Each subnetwork controls the IP address range used for instances that are allocated to that subnetwork. The IP ranges of the different subnetworks in a network might be non-contiguous. There are two options for using subnetworks:
  * Auto subnet network automatically assigns a subnetwork IP prefix range to each region in your network. The instances created in a zone in a specific region in your network get assigned an IP allocated from the regional subnetwork range. The default network for a new project is an auto subnet network.
  * Custom subnet network allows you to manually define subnetwork prefixes for each region in your network. There can be zero, one, or several subnetwork prefixes created per region for a network. In order to create an instance in a zone, you must have previously created at least one subnetwork in that region. At instance creation time, you will need to specify the subnetwork in the region that the instance IP should be allocated from.
* Reference: https://cloud.google.com/compute/docs/subnetworks

***

## Q24
```
Which of the following is not a valid metric for triggering autoscaling?

A. Google Cloud Pub/Sub queuing
B. Average CPU utilization
C. Stackdriver Monitoring metrics
D. App Engine Task Queues
```

### Feedback
* Correct Answer: D

### References
* To create an autoscaler, you must specify the autoscaling policy and a target utilization level that the autoscaler uses to determine when to scale the group. You can choose to scale using the following policies:
  * Average CPU utilization
  * Stackdriver Monitoring metrics
  * HTTP load balancing serving capacity, which can be based on either utilization or requests per second.
  * Google Cloud Pub/Sub queuing workload (Alpha)
* Reference: https://cloud.google.com/compute/docs/autoscaler/

***

## Q25
```
Which of the following features makes applying firewall settings easier?

A. Service accounts
B. Tags
C. Metadata
D. Labels
```

### Feedback
* Correct Answer: B

### References
* Assign tags to help you easily apply networking or firewall settings. Tags are used by networks and firewalls to identify which instances that certain firewall rules apply to. For example, if there are several instances that perform the same task, such as serving a large website, you can tag these instances with a shared word or term and then use that tag to give HTTP access to those instances. Tags are also reflected in the metadata server, so you can use them for applications running on your instances.
  * https://cloud.google.com/compute/docs/label-or-tag-resources

***

## Q26
```
What option does Cloud SQL offer to help with high availability?

A. Point-in-time recovery
B. The AlwaysOn setting
C. Snapshots
D. Failover replicas
```

### Feedback
* Correct Answer: D

### References
* When you create a Second Generation instance, you can configure it for high availability; Cloud SQL creates the failover replica at the same time that it creates the master.
  * https://cloud.google.com/sql/docs/configure-ha#test

***

## Q27
```
Regarding Compute Engine: when executing a startup script on a Linux server which user does the instance execute the script as?

A. ubuntu
B. The Google provided "gceinstance" user
C. Whatever user you specify in the console
D. root
```

### Feedback
* Correct Answer: D

### References
* The instance always executes startup scripts as root, and only executes those scripts after it creates any new users whose SSH keys are included in the instance metadata.
  * https://cloud.google.com/compute/docs/startupscript

***

## Q28
```
Which of the following methods will not cause a shutdown script to be executed?

A. When an instance shuts down through a request to the guest operating system
B. A preemptible instance being terminated
C. An instances.reset API call
D. Shutting down via the cloud console
```

### Feedback
* Correct Answer: C

### References
* Shutdown scripts execute when an instance is scheduled to restart or terminate. There are many ways to restart or terminate an instance, but only some actions trigger the shutdown script to run. A shutdown script runs as part of the following actions:
  * When an instance shuts down due to an instances.delete request or an instances.stoprequest to the API.
  * When Compute Engine stops a preemptible instance as part of the preemption process.
  * When an instance shuts down through a request to the guest operating system, such as sudo shutdown or sudo reboot.
  * When you shut down an instance manually through the Cloud Platform Console or the gcloud compute tool.
  * The shutdown script will not run if the instance is reset using instances().reset.
* Reference: https://cloud.google.com/compute/docs/shutdownscript

***

## Q29
```
Which type of account would you use in code when you want to interact with Google Cloud services?

A. Google group
B. Service account
C. Code account
D. Google account
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/iam/docs/overview

***

## Q30
```
Which of the following is not an IAM best practice?

A. Use primitive roles by default
B. Treat each component of your application as a separate trust boundary
C. Grant roles at the smallest scope needed
D. Restrict who has access to create and manage service accounts in your project
```

### Feedback
* Correct Answer: A

### References
* Treat each component of your application as a separate trust boundary. If you have multiple services that requires different permissions, create a separate service account for each of the services so that they can be permissioned differently.
* Grant primitive roles in the following cases:
  * when the Cloud Platform service does not provide a predefined role. See the predefined roles table for a list of all available predefined roles.
  * when you want to grant broader permissions for a project. This often happens when you're granting permissions in development or test environments.
  * when you need to allow a member to modify permissions for a project, you'll want to grant them the owner role because only owners have the permission to grant access to other users for projects.
  * when you work in a small team where the team members don't need granular permissions.
* Remember that a policy set on a child resource cannot restrict access granted on its parent.
* Check the policy granted on every resource and make sure you understand the hierarchical inheritance.
* Grant roles at the smallest scope needed. For example, if a user only needs access to publish Pub/Sub topic, grant the Publisher role to the user for that topic.
* Restrict who can act as service accounts. Users who are granted the Service Account Actor role for a service account can access all the resources for which the service account has access. Therefore be cautious when granting the Service Account Actor role to a user.
Restrict who has access to create and manage service accounts in your project.
* Granting owner role to a member will allow them to modify the IAM policy. Therefore grant the owner role only if the member has a legitimate purpose to manage the IAM policy. This is because as your policy contains sensitive access control data and having a minimal set of users manage it will simplify any auditing that you may have to do.
* https://cloud.google.com/iam/docs/using-iam-securely

***

## Q31
```
Which of the following would not reduce your recovery time in the event of a disaster?

A. Make it as easy as possible to adjust the DNS record to cut over to your warm standby server.
B. Replace your warm standby server with a hot standby server.
C. Use a highly preconfigured machine image for deploying new instances.
D. Replace your active/active hybrid production environment (on-premises and GCP) with a warm standby server.
```

### Feedback
* Correct Answer: D

### References
* https://cloud.google.com/solutions/disaster-recovery-cookbook
* Making it easier to do the DNS adjustment will reduce the recovery time for the warm standby model, though.
* A hot standby server automatically fails over in the event that the main instance becomes unhealthy, so it has a lower recovery time than a warm standby server, which requires a manual failover.
* Typically, the smaller your RTO (Recovery Time Objective) is, the more preconfigured you will want your image to be.


***

## Q32
```
Which of the following is not a best practice for mitigating Denial of Service attacks on your Google Cloud infrastructure?

A. Block SYN floods using Cloud Router
B. Isolate your internal traffic from the external world
C. Scale to absorb the attack
D. Reduce the attack surface for your GCE deployment
```

### Feedback
* Correct Answer: A

### References
* These are all best practices for mitigating Denial of Service attacks:
  * Reduce the attack surface for your GCE deployment
  * Scale to absorb the attack -
  * Isolate your internal traffic from the external world
* Cloud Router is used to dynamically update VPN routes. It cannot block SYN floods. On the other hand, Google's Frontend infrastructure, which terminates user traffic, automatically scales to absorb certain types of attacks (e.g., SYN floods) before they reach your compute instances.
Reference: https://cloud.google.com/files/GCPDDoSprotection-04122016.pdf

***

## Q33
```
Which is the fastest instance storage option that will still be available when an instance is stopped?

A. Local SSD
B. Standard Persistent Disk
C. SSD Persistent Disk
D. RAM disk
```

### Feedback
* Correct Answer: C

### References
* Local SSDs and RAM disks disappear when you stop an instance. Standard Persistent Disks and SSD Persistent Disks both survive when you stop an instance, but SSD Persistent Disks have up to 4 times the throughput and up to 40 times the I/O operations per second of a Standard Persistent Disk.
  * https://cloud.google.com/compute/docs/disks/
***

## Q34
```
Which of these statements about Microsoft licenses is true?

A. You can migrate your existing Microsoft application licenses to Compute Engine instances, but not your Microsoft Windows licenses.
B. You can migrate your existing Microsoft Windows and Microsoft application licenses to Compute Engine instances.
C. You cannot migrate your existing Microsoft Windows or Microsoft application licenses to Compute Engine instances.
D. You can migrate your existing Microsoft Windows licenses to Compute Engine instances, but not your Microsoft application licenses.
```

### Feedback
* Correct Answer: A

### References
* You cannot migrate your existing Windows Server licenses to Compute Engine, but you can bring your existing Microsoft Application Licenses to your Windows Server instances to run specific applications.
* https://cloud.google.com/compute/docs/instances/windows/#licensing_for_windows_server_images

***

## Q35
```
Which database services support standard SQL queries?

A. Cloud Bigtable and Cloud SQL
B. Cloud Spanner and Cloud SQL
C. Cloud SQL and Cloud Datastore
D. Cloud SQL
```

### Feedback
* Correct Answer: B

### References
* Cloud SQL is a managed service for MySQL and PostgreSQL, which both support SQL queries. Cloud Spanner supports SQL queries. Cloud Bigtable and Cloud
Datastore are NoSQL databases.
* https://cloud.google.com/products/storage/

***

## Q36
```
Which statement about IP addresses is false?
A. You are charged for a static external IP address for every hour it is in use.
B. You are not charged for ephemeral IP addresses.
C. Google Cloud Engine supports only IPv4 addresses, not IPv6.
D. You are charged for a static external IP address when it is assigned but unused.
```

### Feedback
* Correct Answer: B
* Compare: A

### References
* https://cloud.google.com/compute/pricing#ipaddress
  * Only internal IP is not charged
```
A. FALSE - When it's attached to ForwardRule, NAT, CloudAPP VNET, the cost is 0
B. FALSE - Ephemeral addresses are chargeable when they are attached to Standard/Preemptible VMs
C. FALSE - GCP support Ipv6
D. TRUE - When assigned (read attached to VM) but unused, (Read VM is stopped), one is still charged.
```
* https://cloud.google.com/vpc/network-pricing
```
A is TRUE --- Static IP address (assigned but unused) --- charges $0.010
D is TRUE --- Static and ephemeral IP addresses in use on standard VM instances --- Charged $0.004
Static and ephemeral IP addresses in use on preemptible VM instances --- Charged $0.002
C is TRUE
B is FALSE -- which is our answer
```
* https://cloud.google.com/load-balancing/docs/ipv6

***

## Q37
```
Which Google Cloud Platform service requires the least management because it takes care of the underlying infrastructure for you?

A. Container Engine
B. Cloud Engine
C. App Engine
D. Docker containers running on Cloud Engine
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/compute/docs/faq#how_do_google_app_engine_and_product_name_relate_to_each_other

***

## Q38
```
To ensure that your application will handle the load even if an entire zone fails, what should you do?

A. Don't select the "Multizone" option when creating your managed instance group.
B. Spread your managed instance group over two zones and overprovision by 100%.
C. Create a regional unmanaged instance group and spread your instances across multiple zones.
D. Overprovision your regional managed instance group by at least 50%.
```

### Feedback
* Correct Answer: D

### References
* To account for the extreme case where one zone fails or an entire group of instances stops responding, Compute Engine strongly recommends overprovisioning your managed instance group by at least 50%. Spreading instances across three zones already helps you preserve at least 2/3 of your serving capacity and the other two zones in the region can continue to serve traffic without interruption. By overprovisioning to 150%, you can ensure that if 1/3 of the capacity is lost, 100% of traffic is supported by the remaining zones.
* You need to select the "Multizone" option (or the --region flag if you're using the gcloud command) when creating a managed instance group. It is only possible to create regional managed instance groups. You cannot create regional unmanaged instance groups.
* https://cloud.google.com/compute/docs/instance-groups/distributing-instances-with-regional-instance-groups#provisioning_the_correct_managed_instance_group_size

***

## Q39
```
If you do not grant a user named Bob permission to access a Cloud Storage bucket,
 but then use an ACL to grant access to an object inside that bucket to Bob, what will happen?

A. Bob will be able to access all of the objects inside the bucket because he was granted access to at least one object in the bucket.
B. Bob will be able to access the object because bucket and object ACLs are independent of each other.
C. Bob will not be able to access the object because he does not have access to the bucket.
D. It is not possible to grant access to an object when it is inside a bucket for which a user does not have access.
```

### Feedback
* Correct Answer: B

### References
* Bucket and object ACLs are independent of each other, which means that the ACLs on a bucket do not affect the ACLs on objects inside that bucket. It is possible for a user without permissions for a bucket to have permissions for an object inside the bucket. For example, you can create a bucket such that only GroupA is granted permission to list the objects in the bucket, but then upload an object into that bucket that allows GroupB READ access to the object. GroupB will be able to read the object, but will not be able to view the contents of the bucket or perform bucket-related tasks.
* https://cloud.google.com/storage/docs/best-practices#security

***

## Q40
```
To set up a virtual private network between your office network and Google Cloud Platform
 and have the routes automatically updated when the network topology changes,
 what is the minimal number of each type of component you need to implement?

A. 2 Cloud VPN Gateways and 1 Peer Gateway
B. 1 Cloud VPN Gateway, 1 Peer Gateway, and 1 Cloud Router
C. 2 Peer Gateways and 1 Cloud Router
D. 2 Cloud VPN Gateways and 1 Cloud Router
```

### Feedback
* Correct Answer: B

### References
* VPC networks allow you to regionally segment the network IP space into prefixes (subnets) and control which prefix a VM instance's internal IP address is allocated from. If you want to avoid statically managing these subnets including the burden of adding and removing related static routes for your VPN, you can do so by enabling dynamic routing for your VPNs using Cloud Router.
* The diagram at https://cloud.google.com/compute/images/cloudrouter/cr-w-subnets.svg shows a VPN Gateway, a Peer Gateway, and a Cloud Router.
* https://cloud.google.com/compute/docs/cloudrouter#cloud_router_for_vpns_with_vpc_networks

***

## Q41
```
Which of the following statements about encryption on GCP is not true?

A. Google Cloud Platform encrypts customer data stored at rest by default.
B. Each encryption key is itself encrypted with a set of master keys.
C. If you want to manage your own encryption keys for data on Google Cloud Storage, the only option is Customer-Managed Encryption Keys (CMEK) using Cloud KMS.
D. Data in Google Cloud Platform is broken into subfile chunks for storage, and each chunk is encrypted at the storage level with an individual encryption key.
```

### Feedback
* Correct Answer: C

### References
* There are 3 ways to manage your own encryption keys when using Google :
  * Customer-managed encryption keys (CMEK) using Cloud KMS allow you to manage your own keys that are hosted on GCP.
  * Customer-supplied encryption keys (CSEK) allow you to manage your own keys on premise, but still use them on GCP.
  * With client-side encryption, you encrypt the data before you send it to GCP.
* Google Cloud Platform encrypts customer data stored at rest by default, with no additional action required from you.
* Data in Google Cloud Platform is broken into subfile chunks for storage, and each chunk is encrypted at the storage level with an individual encryption key. The key used to encrypt the data in a chunk is called a data encryption key (DEK). Because of the high volume of keys at Google, and the need for low latency and high availability, these keys are stored near the data that they encrypt. The DEKs are encrypted with (or "wrapped" by) a key encryption key (KEK).
* Customers can choose which key management solution they prefer for managing the KEKs that protect the DEKs that protect their data.
* https://cloud.google.com/security/encryption-at-rest/

***

## Q42
```
Which database service requires that you configure a failover replica to make it highly available?

A. Cloud Spanner
B. Cloud SQL
C. BigQuery
D. Cloud Datastore
```

### Feedback
* Correct Answer: B

### References
* https://cloud.google.com/sql/docs/mysql/configure-ha


***

## Q43
```
Which of these is not a principle you should apply when setting roles and permissions?

A. Whenever possible, assign roles to groups instead of to individuals.
B. Grant users the appropriate permissions to facilitate least privilege
C. Whenever possible, assign primitive roles rather than predefined roles.
D. Audit all policy changes by checking the Cloud Audit Logs.
```

### Feedback
* Correct Answer: C

### References
* https://cloud.google.com/iam/docs/using-iam-securely

***

## Q44
```
Which of these is not a recommended method of authenticating an application with a Google Cloud service?

A. Use the gcloud and/or gsutil commands.
B. Request an OAuth2 access token and use it directly.
C. Embed the service account's credentials in the application's source code.
D. Use one of the Google Cloud Client Libraries.
```

### Feedback
* Correct Answer: C

### References
* Do not embed secrets related to authentication in source code, such as API keys, OAuth tokens, and service account credentials.
* Authenticating applications using service account credentials
* Client libraries can use Application Default Credentials to authenticate with Google APIs and send requests to those APIs. For some applications, you might need to request an OAuth2 access token and use it directly without going through a client library or using the gcloud or gsutil tools. Some applications might use commands from the gcloud and gsutil tools, which are included by default in most Compute Engine images. These tools automatically recognize an instance's service account and relevant permissions granted to the service account.
* https://cloud.google.com/docs/authentication#token_lifecycle_management

***

## Q45
```
What are two different features that fully isolate groups of VM instances?

A. Firewall rules and subnetworks
B. Networks and subnetworks
C. Subnetworks and projects
D. Projects and networks
```

### Feedback
* Correct Answer: D

### References
* Google uses software-defined networking that enables you to subject every packet to security checks, thereby enabling complete isolation of Cloud Platform projects.
* Networks within projects are used to isolate groups of VM instances. Subnetworks on Compute Engine enable you to control the address space in which VM instances are created, while maintaining the ability to route between them.
* Firewall rules only restrict incoming network traffic. They cannot restrict outgoing network traffic.
* https://cloud.google.com/docs/enterprise/best-practices-for-enterprise-organizations#use_projects_to_fully_isolate_resources

***

## Q46
```
Suppose you have a web server that is working properly, but you can't connect to its instance VM over SSH. 
Which of these troubleshooting methods can you use without disrupting production traffic? (Select 3 answers.)

A. Create a snapshot of the disk and use it to create a new disk; then attach the new disk to a new instance
B. Use netcat to try to connect to port 22
C. Access the serial console output
D. Create a startup script to collect information.
```

### Feedback
* Correct Answer: ABC

### References
* If you modify your firewall rules, it could prevent traffic from flowing to your VM.
* You can't attach the VM instance's disk to a new instance without detaching it from the existing instance first, which would require shutting down the instance.
* If you create a startup script to collect information, you will have to restart your VM instance to run the script.
* You can view the serial console output without disrupting traffic. Running commands in the interactive serial console, on the other hand, could disrupt operations.
* Connecting to port 22 using netcat will only affect the SSH server on the VM, since that is the only service that listens on port 22.
You can create a snapshot of a VM instance's disk without disrupting the VM's operation.
* https://cloud.google.com/compute/docs/troubleshooting#ssherrors

***

## Q47
```
To configure Stackdriver to monitor a web server and let you know if it goes down, what steps do you need to take? (Select 2 answers.)

A. Install the Stackdriver Logging Agent on the web server
B. Create an alerting policy
C. Install the Stackdriver Monitoring Agent on the web server
D. Create an uptime check
```

### Feedback
* Correct Answer: BD

### References
* Uptime checks verify that your web server is always accessible. The alerting policy controls who is notified if the uptime checks should fail.
You don't need to install the Stackdriver Monitoring Agent to get downtime alerts. The agent provides additional information, but it's not required.  The StackdriverLogging Agent is for additional logging, not for alerts.
* Using the Monitoring agent is optional. Stackdriver Monitoring can access some metrics without the Monitoring agent, including CPU utilization, some disk traffic metrics, network traffic, and uptime information. [https://cloud.google.com/monitoring/agent/#purpose]
* https://cloud.google.com/monitoring/quickstart-lamp#gs-checks

***

## Q48
```
Which of these tools can you use to copy data from AWS S3 to Cloud Storage? (Select 2 answers.)

A. Cloud Storage Transfer Service
B. S3 Storage Transfer Service
C. Cloud Storage Console
D. gsutil
```

### Feedback
* Correct Answer: AD

### References
* Cloud Storage Transfer Service transfers data from an online data source to a data sink. Your data source can be an Amazon Simple Storage Service (Amazon S3) bucket, an HTTP/HTTPS location, or a Google Cloud Storage bucket. Your data sink (the destination) is always a Google Cloud Storage bucket.
* You can use Cloud Storage Transfer Service to:
  * Back up data to a Google Cloud Storage bucket from other storage providers.
  * Move data from a Multi-Regional Storage bucket to a Nearline Storage bucket to lower your storage costs.
* https://cloud.google.com/storage/transfer/

***

## Q49
```
What are two of the actions you can take to troubleshoot a virtual machine instance that won't start up at all? (Select 2 answers.)

A. Increase the CPU and memory on the instance by changing the machine type.
B. Validate that your disk has a valid file system.
C. Examine your virtual machine instance's serial port output.
D. Connect to your virtual machine instance using SSH.
```

### Feedback
* Correct Answer: BC

### References
* 

***

## Q50
```
Which statements about application load testing are true? (Select 2 answers.)

A. You should test at the maximum load that you expect to encounter.
B. You should test at 50% more than the maximum load that you expect to encounter.
C. It is not necessary to test sudden increases in traffic since GCP scales seamlessly.
D. Your load tests should include testing sudden increases in traffic.
```

### Feedback
* Correct Answer: AD

### References
* Your tests should be designed to simulate real world traffic as closely as possible. You should test at the maximum load that you expect to encounter.
* In addition, some applications will get a sudden increase in load, and you will need to predict the rate of increase. If you are expecting spikey load, you should also test how your application performs when traffic suddenly increases.
* Although GCP services scale quickly, they do not scale instantaneously, which is why you should test sudden increases in traffic.
* https://cloud.google.com/appengine/articles/scalability#loadtesting

***

## Q51
```
Which of these statements about resilience testing are true? (Select 2 answers.)

A. In a resilience test, your application should keep running with little or no downtime.
B. To test the resilience of an autoscaling instance group, you can terminate a random instance within that group.
C. In order for an application to survive instance failures, it should not be stateless.
D. Resilience testing is the same as disaster recovery testing.
```

### Feedback
* Correct Answer: AB

### References
* Resilience testing is similar to disaster recovery testing because you're testing what happens when infrastructure fails, but the difference is that in resilience testing, you're expecting your application to keep running, with little or no downtime. With disaster recovery testing, some downtime is expected.
* One common testing scenario is to terminate a random instance within an autoscaling instance group. Netflix created software called Chaos Monkey that automates this sort of testing. If your application in the autoscaling instance group is stateless, then it should be able to survive this sort of failure without any noticeable impact on users.
* https://cloudacademy.com/google/managing-your-google-cloud-infrastructure-course/testing.html

***

## Q52
```
Which combination of Stackdriver services will alert you about errors generated by your applications and help you locate the root cause in the code?

A. Monitoring, Trace, and Debugger
B. Monitoring and Error Reporting
C. Debugger and Error Reporting
D. Alerts and Debugger
```

### Feedback
* Correct Answer: C

### References
* Stackdriver Error Reporting keeps track of errors in your applications and can be configured to alert you when an error occurs.
* Stackdriver Debugger lets you inspect the state of an application at any code location. If you click on an error displayed in Error Reporting, it will put you into the associated application's source code in the Debugger so you can diagnose the problem.
* Stackdriver Monitoring gives real-time updates on performance metrics and uptime, not application errors. There is no service called Stackdriver Alerts, although alerting is a capability of Stackdriver Monitoring.
* Stackdriver Trace collects latency data from your applications. It is useful for locating performance bottlenecks, not application errors.
* https://cloud.google.com/products/

***

## Q53
```
If you have configured Stackdriver Logging to export logs to BigQuery,
 but logs entries are not getting exported to BigQuery, what is the most likely cause?

A. The Cloud Data Transfer Service has not been enabled.
B. There isn't a firewall rule allowing traffic between Stackdriver and BigQuery.
C. Stackdriver Logging does not have permission to write to the BigQuery dataset.
D. The size of the Stackdriver log entries being exported exceeds the maximum capacity of the BigQuery dataset.
```

### Feedback
* Correct Answer: C

### References
* When you create a sink, Stackdriver Logging creates a new service account for the sink, called a unique writer identity. In order to write logs to a BigQuery dataset, you must grant the sink's writer identity either Can edit permission or the Writer role. 
* It is not necessary to create a firewall rule to allow traffic between Stackdriver and BigQuery.
* The Cloud Data Transfer Service is for importing data to Google Cloud Platform from an external source.
* BigQuery can easily handle any volume of Stackdriver logs.
* https://cloud.google.com/logging/docs/export/configure_export_v2#errors_exporting_to_bigquery

***

## Q54
```
You can use Stackdriver to monitor virtual machines on which cloud platforms?

A. Google Cloud Platform, Microsoft Azure
B. Google Cloud Platform
C. Google Cloud Platform, Microsoft Azure, Amazon Web Services
D. Google Cloud Platform, Amazon Web Services
```

### Feedback
* Correct Answer: D

### References
* Cloud Monitoring collects metrics, events, and metadata from Google Cloud, Amazon Web Services (AWS), hosted uptime probes, and application instrumentation.
  * https://cloud.google.com/stackdriver/

***

## Q55
```
To minimize the risk of someone changing your log files to hide their activities, which of the following principles would help? (Select 3 answers.)

A. Restrict usage of the owner role for projects and log buckets.
B. Require two people to inspect the logs.
C. Implement object versioning on the log-buckets.
D. Encrypt the logs using Cloud KMS.
```

### Feedback
* Correct Answer: ABC

### References
* To minimize the risk of inadvertent or malicious changes to your logs, apply the following principles.
  * Least privilege: Grant the least-broad permissions that are required to do the job. Restrict the usage of owner role for projects and log-buckets.
  * Non-repudiation: Cloud Storage automatically encrypts all data before it is written to disk. [Since the logs are automatically encrypted, it's not necessary to use Cloud KMS to encrypt them.] You can provide some additional assurance of non-repudiation by implementing object versioning on the log-buckets. When an object is overwritten or deleted in a bucket, a copy of the object is automatically saved with generation properties that identify it. Unfortunately, this feature can't protect against a project owner deleting the archived object or disabling the versioning.
  * Separation of duties: You can provide some additional assurance of separation of duties. For example, you might require two people to inspect and sign off on the logs. You can copy the log-buckets to a project that has a different owner by using gsutil cp as part of a frequent cron job, or if the amount of data copied will be greater than 10TB of log data at a time, by using the Cloud Storage Transfer Service. This approach can't protect against a project owner who deletes the original bucket before the copy occurs or who disables the original logging.
* https://cloud.google.com/docs/enterprise/best-practices-for-enterprise-organizations#prevent_unwanted_changes_to_logs

***

## Q56
```
If network traffic between one Google Compute Engine instance and another instance is being dropped, what is the most likely cause?

A. The instances are on a network with low bandwidth.
B. The TCP keep-alive setting is too short.
C. The instances are on a default network with no additional firewall rules.
D. A firewall rule was deleted.
```

### Feedback
* Correct Answer: D

### References
* Google Compute Engine (GCE) only allows network traffic that is explicitly permitted by your project's firewall rules to reach your instance. By default, all projects automatically come with a default network that allows certain kinds of connections. If you delete one of the default network firewall rules, then the associated traffic will no longer be allowed.
* Dropped traffic can be caused by the TCP keep-alive setting being too long, not by being too short.
* All GCE instances have high-bandwidth connections.
* https://cloud.google.com/compute/docs/troubleshooting#networktraffic

***

## Q57
```
Which of the following practices can help you develop more secure software? (Select 3 answers.)

A. Penetration tests
B. Integrating static code analysis tools into your CI/CD pipeline
C. Encrypting your source code
D. Peer review of code
```

### Feedback
* Correct Answer: ABD

### References
* There are four basic techniques for analyzing the security of a software application - automated scanning, manual penetration testing, static analysis, and manual code review.
* Despite the many claims that code review is too expensive or time consuming, there is no question that it is the fastest and most accurate way to find and diagnose many security problems. There are also dozens of serious security problems that simply can't be found any other way.
* Encrypting your source code might help with keeping it out of the hands of hackers, but it won't help you develop more secure software.
* https://www.owasp.org/images/2/2e/OWASP_Code_Review_Guide-V1_1.pdf

***

## Q58
```
Which two places hold information you can use to monitor the effects of a Cloud Storage lifecycle policy on specific objects? (Select 2 answers.)

A. Cloud Storage Lifecycle Monitoring
B. Expiration time metadata
C. Access logs
D. Lifecycle config file
```

### Feedback
* Correct Answer: BC

### References
* If a Delete action is specified for a bucket with the Age condition (and no NumberOfNewerVersions condition), then some objects may be tagged with expiration time metadata. An object's expiration time indicates the time at which the object becomes (or became) eligible for deletion by Object Lifecycle Management. The expiration time may change as the bucket's lifecycle configuration changes.
* To find out what lifecycle management actions have been taken, you can enable access logs for your bucket. A value of "GCS Lifecycle Management" in the "cs_user_agent" field in the log entry indicates the action was taken by Google Cloud Storage based on the lifecycle configuration.
* A lifecycle config file is used to configure a lifecycle policy, but it does not contain information about how that policy has affected specific objects.
* There is no service called "Cloud Storage Lifecycle Monitoring".
* https://cloud.google.com/storage/docs/lifecycle#expirationtime

***

## Q59
```
If you have object versioning enabled on a multi-regional bucket, what will the following lifecycle config file do?
{"lifecycle": {
"rule": [ {
"action": {"type": "Delete"},
"condition": {
"age": 30,
"isLive": true } },
{ "action": {
"type": "SetStorageClass",
"storageClass": "COLDLINE"},
"condition": {
"age": 365,
"matchesStorageClass": ["MULTI_REGIONAL"] } } ] } }

A. Archive objects older than 30 days (the second rule doesn't do anything)
B. Delete objects older than 30 days (the second rule doesn't do anything)
C. Archive objects older than 30 days and move objects to Coldline Storage after 365 days
D. Delete objects older than 30 days and move objects to Coldline Storage after 365 days
```

### Feedback
* Correct Answer: C

### References
* If object versioning is enabled and the Delete rule has an "isLive:true" condition, then objects will be archived rather than deleted. If object versioning is disabled, then the first rule would actually delete objects after 30 days and the second rule would never match any objects. The question says that object versioning is enabled, so that's not the case.
* The second rule moves objects older than 365 days from Multi-Regional Storage to Coldline Storage. Since all live objects are archived after 30 days, only archived objects will be old enough to be moved by this rule. Also, since this is a Multi-Regional bucket, this rule will match all archived objects older than 365 days (other than those that have already been moved to Coldline Storage).
* https://cloud.google.com/storage/docs/managing-lifecycles

***

## Q60
```
Which of the following statements about Stackdriver Trace are true? (Select 2 answers.)

A. Stackdriver Trace tracks the performance of the virtual machines running the application.
B. Stackdriver Trace tracks the latency of incoming requests.
C. Applications in App Engine automatically submit traces to Stackdriver Trace. Applications outside of App Engine need to use the Trace SDK or Trace API.
D. To make an application work with Stackdriver Trace, you need to add instrumentation code using the Trace SDK or Trace API, even if the application is in App
```

### Feedback
* Correct Answer: BC

### References
* By default, Stackdriver Trace collects data from any Google App Engine application where the feature is enabled. For other applications, use the Stackdriver Trace API [either directly or through the Trace SDK] to send latency data to Stackdriver Trace [https://cloud.google.com/trace/docs/reference]
* Stackdriver Trace helps you understand how long it takes your application to handle incoming requests from users or other applications, and how long it takes to complete operations like RPC calls performed when handling the requests. [https://cloud.google.com/trace/docs/overview]
* https://cloud.google.com/trace/docs/reference

***

## Q61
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
* Google Cloud Bigtable is a scalable, fully-managed NoSQL wide-column database that is suitable for both real-time access and analytics workloads.
* https://cloud.google.com/storage-options/

***

## Q62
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

### References
* Google Cloud Bigtable is a scalable, fully-managed NoSQL wide-column database that is suitable for both real-time access and analytics workloads.
* https://cloud.google.com/storage-options/

***

## Q63
```
Create an App Engine web application where users can upload images for the next 24 hours. 
Authenticate users via Cloud Identity. (Choose 3)

A. Ensure that the load tests validate the performance of Cloud Bigtable
B. Create a separate Google Cloud project to use for the load-testing environment
C. Schedule the load-testing tool to regularly run against the production environment
D. Ensure all third-party systems your services use are capable of handling high load. 
E. Instrument the production services to record every transaction for replay by the load-testing tool
F. Instrument the load-testing tool and the target services with detailed logging and metrics collection
```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 