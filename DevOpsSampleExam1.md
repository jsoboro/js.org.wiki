## Reference Link
- https://www.examtopics.com/exams/google/professional-cloud-devops-engineer/view/

## Q1

```
You support a Node.js application running on Google Kubernetes Engine (GKE) in production. 
The application makes several HTTP requests to dependent applications. 
You want to anticipate which dependent applications might cause performance issues. 
What should you do?

A. Instrument all applications with Stackdriver Profiler.
B. Instrument all applications with Stackdriver Trace and review inter-service HTTP requests.
C. Use Stackdriver Debugger to review the execution of logic within each application to instrument all applications.
D. Modify the Node.js application to log HTTP request and response times to dependent applications. 
Use Stackdriver Logging to find dependent applications that are performing poorly.
```

### Feedback
Answer is B.
The keyword is "make several requests to dependent app". So you need trace for it.

### Reference
* Cloud Trace: Find performance bottlenecks in production. 
* Cloud Profiler: Continuous CPU and heap profiling to improve performance and reduce costs. 


## Q2

```
You created a Stackdriver chart for CPU utilization in a dashboard within your workspace project. 
You want to share the chart with your Site Reliability Engineering (SRE) team only. 
You want to ensure you follow the principle of least privilege. What should you do?

A. Share the workspace Project ID with the SRE team. Assign the SRE team the Monitoring Viewer IAM role in the workspace project.
B. Share the workspace Project ID with the SRE team. Assign the SRE team the Dashboard Viewer IAM role in the workspace project.
C. Click <Share chart by URL> and provide the URL to the SRE team. Assign the SRE team the Monitoring Viewer IAM role in the workspace project.
D. Click <Share chart by URL> and provide the URL to the SRE team. Assign the SRE team the Dashboard Viewer IAM role in the workspace project.
```

### Feedback
This question is kind of weird because the role is: roles/monitoring.dashboardViewer "Monitoring Dashboard Configuration Viewer" but monitoring viewer its too much access so I tested in console. Dashboard Viewer Provides read-only access to get and list information about all monitoring data and configurations. 
With Dashboard Viewer I would´nt be allowed to see the chart URL, while with monitoring works fine

### Reference
- https://cloud.google.com/iam/docs/understanding-roles


## Q3

```
Your organization wants to implement Site Reliability Engineering (SRE) culture and principles. 
Recently, a service that you support had a limited outage. 
A manager on another team asks you to provide a formal explanation of what happened so they can action remediations. What should you do?

A. Develop a postmortem that includes the root causes, resolution, lessons learned, and a prioritized list of action items. Share it with the manager only.
B. Develop a postmortem that includes the root causes, resolution, lessons learned, and a prioritized list of action items. Share it on the engineering organization's document portal.
C. Develop a postmortem that includes the root causes, resolution, lessons learned, the list of people responsible, and a list of action items for each person. Share it with the manager only.
D. Develop a postmortem that includes the root causes, resolution, lessons learned, the list of people responsible, and a list of action items for each person. Share it on the engineering organization's document portal.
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