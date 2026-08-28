# Prometheus + Grafana Monitoring for a Flask App

Adds observability to a containerized Flask application using Prometheus 
for metrics collection and Grafana for visualization and alerting — no 
AWS or cloud services involved, entirely open-source tooling running 
in Docker.

## How It Works
The Flask app I made in a separate repo (see [https://github.com/AustinA14/flask-app]) exposes a '/metrics' endpoint 
using 'prometheus_flask_exporter', tracking request counts, response 
times, and error counts automatically. Prometheus scrapes this endpoint 
every 15 seconds and stores the data over time. Grafana connects to 
Prometheus as a data source, turning the raw metrics into dashboards, 
and evaluates alert rules on a schedule to catch abnormal activity.

## Tools Used
Docker, Prometheus, Grafana, Flask, prometheus_flask_exporter

## What It Demonstrates
- Instrumenting an existing application with metrics
- Running a full open-source monitoring stack in containers
- Building dashboards using PromQL queries (request rate, average 
  response time)
- Configuring threshold-based alerting

## Challenges
- Understanding the difference between a raw counter metric and a 
  calculated rate, and why `rate()` needs multiple nearby data points 
  to produce a value
- Learning that alert evaluation is periodic, not continuous — a brief 
  spike between two evaluation checks can be missed entirely if it 
  resolves before the next check
- Debugging Grafana's Builder vs. Code query modes, which silently 
  produced "No data" when a raw PromQL function was typed into the 
  simple metric-picker field
