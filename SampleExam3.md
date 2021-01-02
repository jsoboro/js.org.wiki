## Links
* https://www.examtopics.com/exams/google/professional-cloud-architect/view/23/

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
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 