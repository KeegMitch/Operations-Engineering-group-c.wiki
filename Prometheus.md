Prometheus is a monitoring system that allows us to monitor the performance of services with more detail.

1. Download Prometheus

```wget https://github.com/prometheus/prometheus/releases/download/v2.18.0-rc.1/prometheus-2.18.0-rc.1.linux-amd64.tar.gz```


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/12cddc69-a83c-4839-ac19-6cf4f72c4a59)


2. Exstract Prometheus with this command


```tar xvfz prometheus-2.18.0-rc.1.linux-amd64.tar.gz```


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/1c0260b4-32b4-49e3-aa08-3d2ed1638028)


Here is the current prometheus.yml

```
# my global config
global:
  scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets:
      # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
    - targets: ['localhost:9090']

```

