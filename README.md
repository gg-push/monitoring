# Nginx Monitoring Stack

A simple setup to monitor an Nginx server using Prometheus, Grafana, Node Exporter, and Nginx Prometheus Exporter. This stack runs in Docker and provides insights into your Nginx server's performance.

## What's Included
- **Nginx**: Web server with a status endpoint.
- **Prometheus**: Time-series database for collecting metrics.
- **Grafana**: Dashboard for visualizing metrics.
- **Node Exporter**: System-level metrics for the host.
- **Nginx Exporter**: Scrapes Nginx metrics for Prometheus.

## Setup Instructions
1. **Clone the Repository**
   ```bash
   git clone https://github.com/gg-push/monitoring.git
   cd monitoring
   ```

2. **Update Nginx Configuration**
   - Open `nginx.conf` and replace `/path/to/your/site` with your website's root directory.
   - Replace `$your_server_name` with your domain or IP. 

3. **Configure Environment Variables**
   - Open `.env` and set:
     - `G_USER`: Grafana admin username (default: `admin`).
     - `G_PASSWORD`: Grafana admin password (default: `secret`).
     - `NGINX_STATUS_URL`: Nginx status endpoint (default: `http://nginx:8080/nginx_status`).

4. **Run the Stack**
   ```bash
   docker-compose up -d
   ```

5. **Access the Services**
   - **Grafana**: `http://localhost:3000` (login with `G_USER` and `G_PASSWORD`).
   - **Prometheus**: `http://localhost:9090`.
   - **Node Exporter**: `http://localhost:9100`.
   - **Nginx Exporter**: `http://localhost:9113`.

6. **Set Up Grafana**
   - Log in to Grafana.
   - Add Prometheus as a data source (`http://prometheus:9090`).
   - Import or create dashboards for Nginx and system metrics.

## Notes
- Ensure the Nginx status endpoint (`/nginx_status`) is accessible only to `127.0.0.1` for security.
- Customize `prometheus.yml` if you need to adjust scrape intervals or add more targets.
- Stop the stack with `docker compose down`.

## Troubleshooting
- Check container logs: `docker logs <container_name>`.
- Verify that ports `3000`, `9090`, `9100`, and `9113` are not in use.

