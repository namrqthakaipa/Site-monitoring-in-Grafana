
# Site Monitoring in Grafana

This repository contains all the files required to set up **Website / URL Monitoring** on a **Grafana dashboard** using:

* **Blackbox Exporter** (installed locally)
* **Prometheus** (running in Docker)
* **Grafana** (for dashboards and visualization)

---

## 📦 Components Used

| Component             | Location         | Description                            |
| --------------------- | ---------------- | -------------------------------------- |
| **Blackbox Exporter** | Local machine    | Performs probes on URLs/services       |
| **Prometheus**        | Docker container | Scrapes metrics from Blackbox Exporter |
| **Grafana**           | Browser UI       | Visualizes Prometheus metrics          |
| **prometheus.yml**    | Host machine     | Prometheus scrape configuration        |
| **blackbox.yml**      | Local machine    | Probing modules configuration          |

---

## 🛠️ Installation Steps

### 1️⃣ Install Blackbox Exporter (Locally)

Download from the official Prometheus repository:

👉 [https://github.com/prometheus/blackbox_exporter/releases](https://github.com/prometheus/blackbox_exporter/releases)

Extract the archive and run:

### **Linux / WSL**

```
./blackbox_exporter --config.file=blackbox.yml
```

Verify that it is running:

```
http://localhost:9115
```

---

## 2️⃣ Run Prometheus Using Docker

Pull the official Docker image:

```
docker pull prom/prometheus
```

Run Prometheus with your `prometheus.yml`:

```
docker run -d \ 
  --name=prometheus \ 
  -p 9090:9090 \ 
  -v /path/to/prometheus.yml:/etc/prometheus/prometheus.yml \ 
  prom/prometheus
```

Open Prometheus:

```
http://localhost:9090
```

---

## 📊 Grafana Dashboard Queries

These are the metrics used in Grafana panels.

### **1️⃣ HTTP Status Code**

```
probe_http_status_code
```
<img width="191" height="218" alt="image" src="https://github.com/user-attachments/assets/998fe9cc-7a38-4044-b355-08d3f18f808a" />


### **2️⃣ SSL Usage**

```
sum by(instance) (probe_http_ssl)
```
<img width="268" height="230" alt="image" src="https://github.com/user-attachments/assets/95eb9ddf-f079-4cee-8bf1-2e5978dd8d3c" />

### **3️⃣ Response Time (Average per Phase)**

```
avg by(phase) (probe_http_duration_seconds)
```
<img width="449" height="202" alt="image" src="https://github.com/user-attachments/assets/8f684ec4-9892-4beb-9147-7d1ac85c2a3d" />

---

## ✔️ Final Output

This setup helps you:

* Monitor website uptime
* View response codes
* Track SSL
* Analyze response duration


---



