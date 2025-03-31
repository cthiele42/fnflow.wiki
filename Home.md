Welcome to the fnflow wiki!

Just to not to forget:
# REQUIREMENTS

## Projector
- writing in batches to a configured index (index is derived from topic name)
- projector is put in its own application
- needs manager support (extra endpoints)

## Metrics (business process monitoring)
## Prometheus and Grafana
- static dashboards
    - Opensearch
    - Kubernetes
    - Kafka
    - Applications
- Dynamic dashboards

## DataProcessor
- ingesting data
- needs manager support (extra endpoints)
## TestDataProcessor
- creating test mass data

## ConfigGenerator
- creating configs (as message) for data processor
- can be scheduled
- needs manager support (extra endpoints) providing scheduler support (cronjob)

## Overall Documentation
