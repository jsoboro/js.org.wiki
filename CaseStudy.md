# Sample Case Studies

## [[Mountkirk Games|https://cloud.google.com/certification/guides/cloud-architect/casestudy-mountkirkgames-rev2]]
* Industry
  * Gaming
* Current Environment
  * Cloud (other cloud vendor)
* Migration Approach
  * Another cloud to GCP
* Compute
  * Managed Instance Group(MIG) w/ Autoscaling enabled
  * OS: Hardened Linux distro
* Storage & Database
  * File Uploading -> Cloud Storage
  * Store User Profile -> Datastore
* Big Data
  * Streaming -> Pub/Sub
  * ETL -> Dataflow
  * Reporting & TimeSeries -> BigQuery
* Proposed Architecture
  * [[Gaming Architecture|https://gcp.solutions/diagram/gaming-analytics]]

## [[Dress4Win|https://cloud.google.com/certification/guides/cloud-architect/casestudy-dress4win-rev2]]
* Industry
  * E-Commerce (Personal Wardrobe)
* Current Environment
  * On Premise
* Migration Approach
  * Phase wise. Dev + Test in 1st Phase. 
  * DR in Cloud -> Hybrid Cloud. Rehost
* Compute
  * MIG with Custom Machine Type
  * OS: Ubuntu LTS v16.04(Supported)
* Storage & Database
  * MySQL -> CloudSQL with PD Cluster
  * Redis -> Memory Store/ Redis on GCE
  * NAS -> Cloud Storage
* Big Data
  * Apache Hadoop -> DataProc
  * Rabbit MQ -> Pub/Sub (Refactor) or Rabbit MQ on Compute Engine(GCE) which is Rehost(Lift & Shift)
* Others
  * Stackdriver, Jenkins, Cloud Deployment Manager, Cloud VPN, DR

## [[TerramEarth|https://cloud.google.com/certification/guides/cloud-architect/casestudy-terramearth-rev2]]
* Industry
  * Heavy Equipment Manufacturer
* Current Environment
  * On Premise
* Migration Approach
  * Decrease unplanned vehicle downtime by moving to GCP
* Compute
  * Compute Engine with Custom Machine Type & BigQuery Access Scope enabled
  * OS: Linux & Windows (2008 R2)
* Storage & Database
  * Gzip CSV File upload -> Cloud Storage
* Big Data
  * Data Warehouse -> BigQuery with ML
  * Dataflow
  * Pub/Sub
* Others
  * Backup Strategy (DR)
* Proposed Architecture
  * [[IoT based Architecture|https://gcp.solutions/diagram/iot-mqtt]]