# Docker Nginx + ELK + Filebeat Stack

This repository contains a Docker-based setup of Nginx with ELK (Elasticsearch, Kibana) and Filebeat to collect and visualize Nginx logs. Ideal for learning, testing, or lightweight log monitoring.

---

## Features

- Runs Nginx web server with Docker
- Collects logs via Filebeat
- Stores logs in Elasticsearch
- Visualizes logs in Kibana
- Easy to start/stop using Docker Compose

---

## Prerequisites

- Docker
- Docker Compose
- Basic understanding of Docker containers

---

## Running the Stack

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/docker-nginx-elk.git
cd docker-nginx-elk
```

2. Build and start the containers:

```bash
docker-compose up --build
```
3. Access services:

- Nginx: http://localhost:8080
- Kibana: http://localhost:5601
- Elasticsearch API: http://localhost:9200/_cat/indices?v


 4. Usage / Testing Logs
```markdown
## Testing Logs

Send some requests to Nginx to generate logs:

```bash
for i in {1..10}; do curl -s http://localhost:8080 > /dev/null; done
```

5. Screenshots / Diagrams (Optional but Recommended)
- These are the screenshots of -
- **Docker Compose logs** <img width="1353" height="706" alt="image" src="https://github.com/user-attachments/assets/f89bdc8e-b214-44e9-8f61-20405b88d7b1" />
- **Kibana Discover page** <img width="1919" height="965" alt="Screenshot from 2026-03-02 18-23-21" src="https://github.com/user-attachments/assets/7fd1bc5b-6a65-4788-ac29-7aa833d6dbf8" />
- **Filebeat running** <img width="1919" height="965" alt="Screenshot from 2026-03-02 18-21-50" src="https://github.com/user-attachments/assets/c39da77f-1b11-415e-8924-8989fa4f3a86" />


- **Stack Architecture**

        +--------+
        | Nginx  |
        +--------+
             |
             v
       +-------------+
       |  Filebeat   |
       +-------------+
             |
             v
       +-----------------+
       | Elasticsearch   |
       +-----------------+
                 |
                 v
           +---------+
           | Kibana  |
           +---------+
  ```
6. Configuration Notes**
```markdown
## Configuration

- Nginx logs are stored in `nginxlogs` volume
- Filebeat config: `filebeat/filebeat.yml`
- Elasticsearch credentials: `elastic/changeme%` (change in production!)
- Modify paths in `filebeat.yml` if your Nginx logs are elsewhere
```

7.Cleanup
```markdown
## Cleanup

Stop and remove all containers:

```bash
docker-compose down
