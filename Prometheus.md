Prometheus is a monitoring system that allows us to monitor the performance of services with more detail.

Issues page for this lab [here](https://github.com/KeegMitch/Operations-Engineering-group-c/wiki/Issues-Prometheus)

# Download and Run Prometheus

1. Download Prometheus on the **`backup`** server

```wget https://github.com/prometheus/prometheus/releases/download/v2.18.0-rc.1/prometheus-2.18.0-rc.1.linux-amd64.tar.gz```


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/12cddc69-a83c-4839-ac19-6cf4f72c4a59)


2. Extract Prometheus with this command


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

note: under scrape_configs is where you list what services you what it to monitor, currently it is monitoring itself.


3. Run Prometheus with this command 

```./prometheus --config.file=prometheus.yml```


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/30d8ec00-5408-4f64-a8b7-8109c7c18d89)

# Using the expression browser and graphing interface
Then by visiting the URL <http://13.75.139.76:9090/targets> you should be able to see the Prometheus giving data about itself as that's what its currently configured for. 


![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/ab18f849-f68c-4ffc-a6cc-c32b50d2811b)
![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/104882397/1e28a4ce-84df-4597-b8b4-5ff3d566e24e)

# Setup Node exporter

1. On the **`backup`** server, download this: `sudo wget https://github.com/prometheus/node_exporter/releases/download/v1.0.0-rc.0/node_exporter-1.0.0-rc.0.linux-amd64.tar.gz`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/5937517d-4212-43a2-acbe-e2990141368e)


2. Extract with this command: `sudo tar xvfz node_exporter-1.0.0-rc.0.linux-amd64.tar.gz`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/dd24387c-5233-4391-b850-2200740131c0)


3. `cd node_exporter-1.0.0-rc.0.linux-amd64` , then run this command : `./node_exporter`
The exporter provides data at the url `http://13.75.139.76:9100`.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/d3286fdc-d285-4830-b656-33e50a41c656)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/a6bf1f9b-bd0d-46c7-803b-3994bf3ac872)


4. Add the following to that file in the `scrape_config` section inside the `prometheus.yml` file:

```yaml
- job_name: ’node’
static_configs:
- targets: [’localhost:9100’]
```

This file’s contents are in YAML, so be sure the indenting is consistent.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/2cb0b470-039f-4dc9-bb5e-04c929b120cf)

5. Run both the node exporter and prometheus on 2 different shells (in their respective directories)
- `./node_exporter`
- `./prometheus --config.file=prometheus.yml`

6. Go to the prometheus target url, you should see this:

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/38bdf88a-4034-4392-95a5-2ac8a1becd4d)

7. Query the Node Exporter’s metrics in the expression browser in the "Graph" tab. 

Examples:

- `node_filesystem_free_bytes` shows free disk space

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/cd67243c-0603-47c6-989c-d3bbef0df271)


- `node_load1` shows the CPU load average.

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/e07803ef-b58f-48d1-b9ad-9fa7733ed038)

**Note:** you can also use the "insert metric at cursor" option for more options

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/78c533f5-122b-4ec8-9219-6c592ab3afeb)

Choosing this as an example:

- `node_timex_maxerror_seconds`

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/3fa5031d-b9e3-48f0-8b22-cec9d2ba0c95)

![image](https://github.com/KeegMitch/Operations-Engineering-group-c/assets/87682183/a177dc64-1e0a-40f1-9aa8-44dd056fe36a)




