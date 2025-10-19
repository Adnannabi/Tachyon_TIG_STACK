
# TIG Stack Setup (Telegraf, InfluxDB, Grafana)

## 1. Start InfluxDB 3 Core

```bash
docker-compose up -d influxdb3-core
docker-compose exec influxdb3-core influxdb3 create token --admin
````

Copy the generated token.

## 2. Configure Environment Variables

Open the `.env` file and update the token:

```
INFLUXDB_TOKEN=your_generated_token
```

Ensure `INFLUXDB_BUCKET` and other required values are already defined in the `.env` file.

## 3. Start Remaining Services

```bash
docker-compose up -d
```

---

# Grafana Setup

## 1. Add InfluxDB Data Source

In Grafana, go to **Settings > Data Sources > Add data source** and fill in:

* **Type**: InfluxDB
* **Language**: SQL
* **URL**:

  * `http://influxdb3-core:8181` for InfluxDB 3 Core
  * `http://influxdb3-enterprise:8181` for InfluxDB 3 Enterprise
* **Database**: Use the value of `INFLUXDB_BUCKET` from your `.env` file
* **Token**: Use the value of `INFLUXDB_TOKEN` from your `.env` file
* Enable **Insecure Connection**

---

## 2. View Dashboard

Save the data source, then import or create your Grafana dashboards to view metrics.


