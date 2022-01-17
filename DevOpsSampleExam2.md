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