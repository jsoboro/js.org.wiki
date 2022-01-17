## Reference Link
- https://www.examtopics.com/exams/google/professional-cloud-devops-engineer/view/13/


## Q45

```
Your company follows Site Reliability Engineering practices. 
You are the Incident Commander for a new, customer-impacting incident. 
You need to immediately assign two incident management roles to assist you in an effective incident response. 
What roles should you assign? (Choose two.)

A. Operations Lead
B. Engineering Lead
C. Communications Lead
D. Customer Impact Assessor
E. External Customer Communications Lead
```

### Feedback
Ans: AC

### Reference
* https://sre.google/workbook/incident-response/
  - "The main roles in incident response are the Incident Commander (IC), Communications Lead (CL), and Operations or Ops Lead (OL)."

## Q46

```
You support an application running on GCP
 and want to configure SMS notifications to your team for the most critical alerts in Stackdriver Monitoring. 
You have already identified the alerting policies you want to configure this for. What should you do?

A. Download and configure a third-party integration between Stackdriver Monitoring and an SMS gateway. Ensure that your team members add their SMS/phone numbers to the external tool.
B. Select the Webhook notifications option for each alerting policy, and configure it to use a third-party integration tool. Ensure that your team members add their SMS/phone numbers to the external tool.
C. Ensure that your team members set their SMS/phone numbers in their Stackdriver Profile. Select the SMS notification option for each alerting policy and then select the appropriate SMS/phone numbers from the list.
D. Configure a Slack notification for each alerting policy. Set up a Slack-to-SMS integration to send SMS messages when Slack messages are received. Ensure that your team members add their SMS/phone numbers to the external integration.
```

### Feedback
Ans: C

To configure SMS notifications, do the following:

In the SMS section, click Add new and follow the instructions. Click Save.

When you set up your alerting policy, select the SMS notification type and choose a verified phone number from the list.

### Reference
- https://cloud.google.com/monitoring/support/notification-options#creating_channels

## Q47

```
You are managing an application that exposes an HTTP endpoint without using a load balancer. 
The latency of the HTTP responses is important for the user experience. 
You want to understand what HTTP latencies all of your users are experiencing. 
You use Stackdriver Monitoring. What should you do?

A. - In your application, create a metric with a metricKind set to DELTA and a valueType set to DOUBLE. - In Stackdriver's Metrics Explorer, use a Stacked Bar graph to visualize the metric.
B. - In your application, create a metric with a metricKind set to CUMULATIVE and a valueType set to DOUBLE. - In Stackdriver's Metrics Explorer, use a Line graph to visualize the metric.
C. - In your application, create a metric with a metricKind set to GAUGE and a valueType set to DISTRIBUTION. - In Stackdriver's Metrics Explorer, use a Heatmap graph to visualize the metric.
D. - In your application, create a metric with a metricKind set to METRIC_KIND_UNSPECIFIED and a valueType set to INT64. - In Stackdriver's Metrics Explorer, use a Stacked Area graph to visualize the metric.
```

### Feedback
- GAUGE Metric : In which value measures a specific instant in time
- DELTA Metric : In which the value measures the change since it was last recorded
- CUMULATIVE metric : In which the value constantly increases over time

Question asks, "Latency of HTTP responses" - This needs to be specific instant in time , which is GAUGE, hence C

A: Incorrect: Stacked bar could be but latency its used with distributions
B: Incorrect: If we used a cumulative the latency would be increasing in the graph.
C: Correct: Latency is commonly measured as a distribution.
D: Incorrect: METRIC_KIND_UNSPECIFIED is not the answer that gcp wanted.

Latency is commonly measured as a distribution. Given a distribution, you can measure various percentiles. For example, you might measure the number of requests that are slower than the historical 99th percentile.

Latency
histogram_quantile(0.9, rate(http_request_duration_seconds_bucket[7d])
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[7d]))


### Reference
- https://cloud.google.com/monitoring/api/v3/kinds-and-types?hl=en
- https://sre.google/workbook/implementing-slos/
- https://cloud.google.com/architecture/adopting-slos/

## Q48

```
Your team is designing a new application for deployment both inside and outside Google Cloud Platform (GCP). 
You need to collect detailed metrics such as system resource utilization. 
You want to use centralized GCP services while minimizing the amount of work required to set up this collection system. 
What should you do?

A. Import the Stackdriver Profiler package, and configure it to relay function timing data to Stackdriver for further analysis.
B. Import the Stackdriver Debugger package, and configure the application to emit debug messages with timing information.
C. Instrument the code using a timing library, and publish the metrics via a health check endpoint that is scraped by Stackdriver.
D. Install an Application Performance Monitoring (APM) tool in both locations, and configure an export to a central data storage location for analysis.
```

### Feedback
Ans: A, as profiler works both inside and outside of GCP

### Reference

## Q49

```

```

### Feedback

### Reference

## Q50

```

```

### Feedback

### Reference

## Q51

```

```

### Feedback

### Reference

## Q52

```

```

### Feedback

### Reference

## Q53

```

```

### Feedback

### Reference

## Q54

```
You are using Stackdriver to monitor applications hosted on Google Cloud Platform (GCP). 
You recently deployed a new application, but its logs are not appearing on the Stackdriver dashboard.
You need to troubleshoot the issue. What should you do?

A. Confirm that the Stackdriver agent has been installed in the hosting virtual machine.
B. Confirm that your account has the proper permissions to use the Stackdriver dashboard.
C. Confirm that port 25 has been opened in the firewall to allow messages through to Stackdriver.
D. Confirm that the application is using the required client library and the service account key has proper permissions.
```

### Feedback
A vs D

Why do you complicate stuff.
A is the answer.
Why not D, because if A is not there D is useless. Question says you are using Stackdriver monitoring, not saying you have an agent installed already. You need the agent to export logs. So first thing you'll always see in the agent is there, and running. Next service account, next client libraries.
I hope this clears your doubts.

The question mention application logs, not only monitoring metrics, so I think "D" is correct.
The stackdriver agent would only provide metrics of resources. I think you need to setup logging "client libraries" on the application in order to have the logs, therefore "D". 

### Reference
- https://cloud.google.com/logging/docs/agent/logging/troubleshooting#verifying_default_service_account_permission
- https://cloud.google.com/logging/docs/reference/libraries

## Q55

```

```

### Feedback

### Reference

## Q56

```
You use Cloud Build to build your application. 
You want to reduce the build time while minimizing cost and development effort. 
What should you do?

A. Use Cloud Storage to cache intermediate artifacts.
B. Run multiple Jenkins agents to parallelize the build.
C. Use multiple smaller build steps to minimize execution time.
D. Use larger Cloud Build virtual machines (VMs) by using the machine-type option.
```

### Feedback
Ans A

A vs D

A is not correct . From the Link shared -https://cloud.google.com/build/docs/speeding-up-builds - Cloud Build is to store previous builds and not intermediate. For Intermediate the ask is to use Kaniko.

If you scroll down. - you can find -- "To increase the speed of your build, select a virtual machine with a higher CPU. Requesting a high-CPU machine may increase the startup time of your build as Cloud Build only starts these machines on demand."

### Reference
- https://cloud.google.com/storage/docs/best-practices
- https://cloud.google.com/build/docs/speeding-up-builds#caching_directories_with_google_cloud_storage
- https://cloud.google.com/build/docs/speeding-up-builds

## Q57

```

```

### Feedback

### Reference


## Q58

```

```

### Feedback

### Reference

## Q59

```
You encounter a large number of outages in the production systems you support. 
You receive alerts for all the outages that wake you up at night. 
The alerts are due to unhealthy systems that are automatically restarted within a minute. 
You want to set up a process that would prevent staff burnout while following Site Reliability Engineering practices. 
What should you do?

A. Eliminate unactionable alerts.
B. Create an incident report for each of the alerts.
C. Distribute the alerts to engineers in different time zones.
D. Redefine the related Service Level Objective so that the error budget is not exhausted.
```

### Feedback
A vs D

I reckon its A, the reason is because it seems like the problem is automatically fixed with an restart of the service after a minute, therefore engineers don't really need to be woken up about these problems. If it failed multiple times or if the restart failed, then the engineer should be woken up

The team may continue to work on non-reliability features if:
The outage was caused by a company-wide networking problem.
The outage was caused by a service maintained by another team, who have themselves frozen releases to address their reliability issues.
The error budget was consumed by users out of scope for the SLO (e.g., load tests or penetration testers).
Miscategorized errors consume budget even though no users were impacted.

answer is c. it follows google SRE and prevents staff burnout. 

### Reference
- https://sre.google/workbook/error-budget-policy/
- https://www.atlassian.com/incident-management/kpis/error-budget
- https://sre.google/workbook/team-lifecycles/

## Q60

```
You have migrated an e-commerce application to Google Cloud Platform (GCP). 
You want to prepare the application for the upcoming busy season. 
What should you do first to prepare for the busy season?

A. Load teat the application to profile its performance for scaling.
B. Enable AutoScaling on the production clusters, in case there is growth.
C. Pre-provision double the compute power used last season, expecting growth.
D. Create a runbook on inflating the disaster recovery (DR) environment if there is growth.
```

### Feedback
The objective of the preparation stage is to test the system's ability to scale for peak user traffic and to document the results. Completing the preparation stage results in architecture refinement to handle peak traffic more efficiently and increase system reliability. This stage also yields procedures for operations and support that help streamline processes for handling the peak event and any issues that might occur. Consider this stage as practice for the peak event from a system and operations perspective.

A is exactly what mentioned above.
B is the step after the preparation stage.

### Reference
- https://cloud.google.com/architecture/black-friday-production-readiness#preparation_stage

## Q61

```
You support a web application that runs on App Engine and uses CloudSQL and Cloud Storage for data storage. 
After a short spike in website traffic,
 you notice a big increase in latency for all user requests,
 increase in CPU use, and the number of processes running the application. 

Initial troubleshooting reveals:
✑ After the initial spike in traffic, load levels returned to normal but users still experience high latency.
✑ Requests for content from the CloudSQL database and images from Cloud Storage show the same high latency.
✑ No changes were made to the website around the time the latency increased.
✑ There is no increase in the number of errors to the users.
You expect another spike in website traffic in the coming days and want to make sure users don't experience latency. 
What should you do?

A. Upgrade the GCS buckets to Multi-Regional.
B. Enable high availability on the CloudSQL instances.
C. Move the application from App Engine to Compute Engine.
D. Modify the App Engine configuration to have additional idle instances.
```

### Feedback
Ans: D

Scaling App Engine scales the number of instances automatically in response to processing volume. This scaling factors in the automatic_scaling settings that are provided on a per-version basis in the configuration file. A service with basic scaling is configured by setting the maximum number of instances in the max_instances parameter of the basic_scaling setting. The number of live instances scales with the processing volume. You configure the number of instances of each version in that service's configuration file. The number of instances usually corresponds to the size of a dataset being held in memory or the desired throughput for offline work. You can adjust the number of instances of a manually-scaled version very quickly, without stopping instances that are currently running, using the Modules API set_num_instances function.

max_idle_instances
Optional. The maximum number of idle instances that App Engine should maintain for this version. Specify a value from 1 to 1000. If not specified, the default value is automatic, which means App Engine will manage the number of idle instances. Keep the following in mind:

A high maximum reduces the number of idle instances more gradually when load levels return to normal after a spike. This helps your application maintain steady performance through fluctuations in request load, but also raises the number of idle instances (and consequent running costs) during such periods of heavy load.

### Reference
- https://cloud.google.com/appengine/docs/standard/python/how-instances-are-managed
- https://cloud.google.com/appengine/docs/standard/python/config/appref

## Q62

```

```

### Feedback

### Reference

## Q63

```

```

### Feedback

### Reference

## Q64

```

```

### Feedback

### Reference

## Q65

```

```

### Feedback

### Reference

## Q66

```
You support a large service with a well-defined Service Level Objective (SLO). 
The development team deploys new releases of the service multiple times a week.
If a major incident causes the service to miss its SLO,
 you want the development team to shift its focus from working on features to improving service reliability.
What should you do before a major incident occurs?

A. Develop an appropriate error budget policy in cooperation with all service stakeholders.
B. Negotiate with the product team to always prioritize service reliability over releasing new features.
C. Negotiate with the development team to reduce the release frequency to no more than once a week.
D. Add a plugin to your Jenkins pipeline that prevents new releases whenever your service is out of SLO.
```

### Feedback
Ans: A

Reason : Incident has not occurred yet, even when development team is already pushing new features multiple times a week.
The option A says, to define an error budget "policy", not to define error budget(It is already present). Just simple means to bring in all stakeholders, and decide how to consume the error budget effectively that could bring balance between feature deployment and reliability.

Error Budget Definition: A "Quantitative" measurement shared between SRE & product teams to balance innovation and stability. Hence first step is defining this "quantitative" error budget(Answer A). Only when there is risk of exceeding error budget then negotiate with product team (stakeholder) to prioritize reliability over features (option B)

Error Budget = 100% - SLO.

### Reference
- https://sre.google/sre-book/embracing-risk/#xref_risk-management_unreliability-budgets

## Q67

```
Your company is developing applications that are deployed on Google Kubernetes Engine (GKE). 
Each team manages a different application. 
You need to create the development and production environments for each team, while minimizing costs. 
Different teams should not be able to access other teams' environments.
What should you do?

A. Create one GCP Project per team. In each project, create a cluster for Development and one for Production. Grant the teams IAM access to their respective clusters.
B. Create one GCP Project per team. In each project, create a cluster with a Kubernetes namespace for Development and one for Production. Grant the teams IAM access to their respective clusters.
C. Create a Development and a Production GKE cluster in separate projects. In each cluster, create a Kubernetes namespace per team, and then configure Identity Aware Proxy so that each team can only access its own namespace.
D. Create a Development and a Production GKE cluster in separate projects. In each cluster, create a Kubernetes namespace per team, and then configure Kubernetes Role-based access control (RBAC) so that each team can only access its own namespace.
```

### Feedback
The answer is D (enterprise multi-tenancy using GKE, reduce costs and control access by RBAC)

### Reference
- https://cloud.google.com/architecture/prep-kubernetes-engine-for-prod#roles_and_groups

## Q68

```

```

### Feedback

### Reference

## Q69

```

```

### Feedback

### Reference

## Q70

```

```

### Feedback

### Reference

## Q71

```
You support a popular mobile game application deployed on Google Kubernetes Engine (GKE) across several Google Cloud regions. 
Each region has multiple Kubernetes clusters. 
You receive a report that none of the users in a specific region can connect to the application. 
You want to resolve the incident while following Site Reliability Engineering practices. 
What should you do first?

A. Reroute the user traffic from the affected region to other regions that don't report issues.
B. Use Stackdriver Monitoring to check for a spike in CPU or memory usage for the affected region.
C. Add an extra node pool that consists of high memory and high CPU machine type instances to the cluster.
D. Use Stackdriver Logging to filter on the clusters in the affected region, and inspect error messages in the logs.
```

### Feedback
Ans: A

Issue is that one region is not serving requests. 
First thing to resolve is make the application responsive to users as soon as possible affected by this issue. 
Look into the error logs later.

### Reference

## Q72

```
You are writing a postmortem for an incident that severely affected users. 
You want to prevent similar incidents in the future. 
Which two of the following sections should you include in the postmortem? (Choose two.)

A. An explanation of the root cause of the incident.
B. A list of employees responsible for causing the incident
C. A list of action items to prevent a recurrence of the incident
D. Your opinion of the incident's severity compared to past incidents
E. Copies of the design documents for all the services impacted by the incident
```

### Feedback
AC

### Reference
- https://cloud.google.com/blog/products/gcp/fearless-shared-postmortems-cre-life-lessons

## Q73

```
You are ready to deploy a new feature of a web-based application to production. 
You want to use Google Kubernetes Engine (GKE) to perform a phased rollout to half of the web server pods.
What should you do?

A. Use a partitioned rolling update.
B. Use Node taints with NoExecute.
C. Use a replica set in the deployment specification.
D. Use a stateful set with parallel pod management policy.
```

### Feedback
Ans: A?

partition rollout only works if the workload is stateful.

### Reference
- https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#partitions
- https://cloud.google.com/kubernetes-engine/docs/how-to/updating-apps#partitioning_a_rollingupdate

## Q74

```
You are responsible for the reliability of a high-volume enterprise application. 
A large number of users report that an important subset of the application's functionality
 `" a data intensive reporting feature `" is consistently failing with an HTTP 500 error. 
When you investigate your application's dashboards,
 you notice a strong correlation between the failures and a metric
 that represents the size of an internal queue used for generating reports. 
You trace the failures to a reporting backend that is experiencing high I/O wait times. 
You quickly fix the issue by resizing the backend's persistent disk (PD). 
How you need to create an availability Service Level Indicator (SLI) for the report generation feature. 
How would you define it?

A. As the I/O wait times aggregated across all report generation backends
B. As the proportion of report generation requests that result in a successful response
C. As the application's report generation queue size compared to a known-good threshold
D. As the reporting backend PD throughout capacity compared to a known-good threshold
```

### Feedback
Ans: B

The question is: "create an availability SLI for the report generation feature." => availability.

### Reference

## Q75

```

```

### Feedback

### Reference


## Q76

```

```

### Feedback

### Reference

## Q77

```
Your development team has created a new version of their service's API. 
You need to deploy the new versions of the API with the least disruption
 to third-party developers and end users of third-party installed applications. 
What should you do?

A. Introduce the new version of the API. 
Announce deprecation of the old version of the API. 
Deprecate the old version of the API. 
Contact remaining users of the old API. 
Provide best effort support to users of the old API. 
Turn down the old version of the API.
B. Announce deprecation of the old version of the API. 
Introduce the new version of the API. 
Contact remaining users on the old API. 
Deprecate the old version of the API. 
Turn down the old version of the API. 
Provide best effort support to users of the old API.
C. Announce deprecation of the old version of the API. 
Contact remaining users on the old API. 
Introduce the new version of the API. 
Deprecate the old version of the API. 
Provide best effort support to users of the old API. 
Turn down the old version of the API.
D. Introduce the new version of the API. 
Contact remaining users of the old API. 
Announce deprecation of the old version of the API. 
Deprecate the old version of the API. 
Turn down the old version of the API. 
Provide best effort support to users of the old API.
```

### Feedback
Ans: A

"A" makes more sense. "Deprecated" = function still works but not supported or recommended.
Hence Introduction --> Announce Deprecation --> Deprecate --> Best effort support --> Turn OFF ...makes perfect sense

### Reference
- https://httptoolkit.tech/blog/how-to-turn-off-your-old-apis/

## Q78

```

```

### Feedback

### Reference

## Q79

```

```

### Feedback

### Reference

## Q80

```
You support a user-facing web application. 
When analyzing the application's error budget over the previous six months,
 you notice that the application has never consumed more than 5% of its error budget in any given time window. 
You hold a Service Level Objective (SLO) review with business stakeholders and confirm that the SLO is set appropriately. 
You want your application's SLO to more closely reflect its observed reliability. 
What steps can you take to further that goal while balancing velocity, reliability, and business needs? (Choose two.)

A. Add more serving capacity to all of your application's zones.
B. Have more frequent or potentially risky application releases.
C. Tighten the SLO match the application's observed reliability.
D. Implement and measure additional Service Level Indicators (SLIs) for the application.
E. Announce planned downtime to consume more error budget, and ensure that users are not depending on a tighter SLO.
```

### Feedback
I would go for B+D:
-A: no, there's no reason to add capacity if we are barely scratching error budget;
-B: everything seems fine, so it's ok to dare with more innovative/risky releases;
-C: no, stakeholders said SLO is ok;
-D: adding additional SLIs (and so SLOs) might be a way to reflect observer reliability more closely;
-E: put the servers down for no reason is a no-no.

### Reference
- https://cloud.google.com/blog/products/management-tools/sre-error-budgets-and-maintenance-windows

## Q81

```

```

### Feedback

### Reference

## Q82

```

```

### Feedback

### Reference

## Q83

```

```

### Feedback

### Reference

## Q84

```

```

### Feedback

### Reference

## Q85

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference


## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference


## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference


## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference

## Q1

```

```

### Feedback

### Reference
