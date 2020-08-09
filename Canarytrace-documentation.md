# Canarytrace documentation ![GitHub issues](https://img.shields.io/github/issues/canarytrace/documentation?color=red&style=flat-square) ![GitHub closed issues](https://img.shields.io/github/issues-closed/canarytrace/documentation?color=green&style=flat-square) ![GitHub pull requests](https://img.shields.io/github/issues-pr/canarytrace/documentation?color=green&style=flat-square)
Stack for functional testing web application and for analyze behavior of web browser.

---

**Note:** 
- This is a living documentation. Click on Watch button for notify when the documentation is updated.
- If you found some mistake, please create a [issue](https://github.com/canarytrace/documentation/issues) or [pull request](https://github.com/canarytrace/documentation/pulls) Thanks 👍

---

## Features
- Based on [webdriver.io v6](https://webdriver.io/)
- E2E Functional testing web application.
- Analyze behavior of a web browser under test.
- Monitoring user journey from end user perspective.
- Analyze performance metrics.
- Collect additional data from browser for analyze and reporting.
- Sniffing browser networking stack.
- Live logging / reporting to Elasticsearch.
- Ready for alerting based on thresholds.
- Ready for processing of collected data by other tools.
- Ready to run on AWS, DigitalOcean, Azure Cloud and GCE via kubernetes.
- Meets the requirement for 1:1:1 pattern.
- Available as Canarytrace Cloud (Software as a Service) and as On-Premise.

### Professional and Developer versions

Canarytrace is distributed in Professional and Developer versions. Professional contains all features plus [Canarytrace Listener](https://github.com/canarytrace/documentation/blob/master/listener/README.md).
- Canarytrace Professional is a paid version and is for testing and monitoring of production environment.
- Canarytrace Developer is for lecture, development of monitor script and testing lower environments such as preprod, test etc.
- Canarytrace Cloud is solution for function testing, monitoring, analyze and measurement NFR your frontend from user perspective from our cloud.


| Feature |                   Canarytrace Professional | Canarytrace Developer |
|---------                   | ------------------------ |----------------|
| [Canarytrace runner](https://github.com/canarytrace/documentation/blob/master/features.md#canarytrace-runner)         | ✓              | ✓       |
| [Test Report and live reporting to elasticsearch](https://github.com/canarytrace/documentation/blob/master/features.md#test-reporting)        | ✓                 | ✓          |
| [Dockerized](https://github.com/canarytrace/documentation/blob/master/docker.md)        | ✓                 | ✓          |
| [Cloning repository to docker](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | ✓          |
| [Store attachments to disk or to AWS S3](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | ✓          |
| [Wait for clickable service](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | ✓          |
| [Wait for perf. entries increase](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | ✓          |
| [Elasticsearch mapping](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | ✓          |
| [Kibana vizualizations and dashboards](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | ✓          |
| [Filebeat and metricbeat logging](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Store performance.entries data](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Coverage Audit](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Memory Intercept](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Performance Audit](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Request Intercept](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Response Intercept](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Console Intercept](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Canarytrace Listener](https://github.com/canarytrace/documentation/blob/master/features.md)         | ✓                 | X          |
| [Canarytrace Listener Thresholds](https://github.com/canarytrace/documentation/blob/master/listener/README.md)         | ✓                 | X          |
| [Canarytrace Listener Alerting](https://github.com/canarytrace/documentation/blob/master/listener/README.md)         | ✓                 | X          |
| [Canarytrace Listener Reporting](https://github.com/canarytrace/documentation/blob/master/listener/README.md)         | ✓                 | X          |
| [Canarytrace Listener Slack integration](https://github.com/canarytrace/documentation/blob/master/listener/README.md)         | ✓                 | X          |
| [Full kubernetes architecture](https://github.com/canarytrace/documentation/blob/master/architecture.md)         | ✓                 | X          |

## Quick start

Run Canarytrace Developer on your local machine
```bash
docker run --name canary --rm -ti -e SPEC=tesla-smoke.js -e AT_DRIVER_HOST_NAME=selen --net canary -v $(pwd):/tmp/canary-tests rdpanek/canarytrace-developer:latest
```
For details continue to demo page for [MacOS](https://github.com/canarytrace/documentation/blob/master/examples/demo-basic-osx.md), [Linux](https://github.com/canarytrace/documentation/blob/master/examples/demo-basic-linux.md) or [Windows](https://github.com/canarytrace/documentation/blob/master/examples/demo-basic-windows.md)

## Topics

- [Architecture](https://github.com/canarytrace/canarytrace-documentation/blob/master/architecture.md)
- [Elasticsearch and compatibility](https://github.com/canarytrace/canarytrace-documentation/blob/master/compatibility.md)
- [CLI Options](https://github.com/canarytrace/canarytrace-documentation/blob/master/cli.md)
- [Canarytrace docker images](https://github.com/canarytrace/documentation/blob/master/docker.md)
- [Deploy Canarytrace to Kubernetes](https://github.com/canarytrace/documentation/blob/master/configuration/kubernetes.md)
- [How to run Elasticsearch and Kibana](https://github.com/canarytrace/documentation/blob/master/elk/howToRunElasticKibana.md)
- [How to setup Kibana](https://github.com/canarytrace/documentation/blob/master/elk/howToSetupKibana.md)


## Examples
- [How to run Canarytrace Developer on MacOS](https://github.com/canarytrace/documentation/blob/master/examples/demo-basic-osx.md)
- [How to run Canarytrace Developer on Linux](https://github.com/canarytrace/documentation/blob/master/examples/demo-basic-linux.md)
- [How to run Canarytrace Developer on Windows 10 Pro](https://github.com/canarytrace/documentation/blob/master/examples/demo-basic-windows.md)
- 🔧 [Extended monitor script](https://github.com/canarytrace/documentation/blob/master/examples/extended-monitor-script.md)
- 🔧 [How to use pool of clients](https://github.com/canarytrace/documentation/blob/master/examples/clients-pool.md)

## Troubleshooting
- 🔧 [Elasticsearch](https://github.com/canarytrace/documentation/blob/master/troubleshooting/elasticsearch.md)

## License

Only Canarytrace Developer is licensed under the [Creative Commons Zero v1.0 Universal](./LICENSE). Canarytrace Professional is paid, please contact us rdpanek@canarytrace.com