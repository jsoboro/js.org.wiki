## Links
* https://www.examtopics.com/exams/google/professional-cloud-architect/view/21/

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

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 
***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 


***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 

***

## Q
```

```

### Feedback
* Correct Answer: 

### References
* 