# ELK.

ELK Stack is used for centralized log management. Logstash collects and processes logs, Elasticsearch stores and searches the logs, and Kibana helps us to visualize logs through dashboards. It helps us monitor applications and troubleshoot issues.

# How can I create a dashboard in Kibana?

1. Create a Data View.
2. Create visualizations.
3. Add visualizations to a dashboard.

## What do you monitor?

- **Application Logs:** Monitor INFO, WARN and ERROR logs.
- **Response Time:** Check how much time APIs take to respond.
- **Request Count:** How many requests hit the application at a particular time.

## What visualizations do you create?

1. Line Chart
2. Pie Chart.

## What is Elasticsearch Index?

An Elasticsearch index is like a database where we store and organize application logs so that we can search and retrieve them easily.

## What is ILM?

ILM (Index Lifecycle Management) is an Elasticsearch feature that automatically manages indexes based on their age, size, or other conditions.

We configured a 30 GB rollover policy. When an index reaches 30 GB, Elasticsearch automatically creates a new index and continues storing logs in it. This process repeats automatically.

- `logstash-000001` → 30 GB
- `logstash-000002` → Next 30 GB
- `logstash-000003` → Next 30 GB
