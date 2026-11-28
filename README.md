# Link Shortener

A URL shortener (Node.js, Express, PostgreSQL) used to practise DevOps: containers, CI/CD, cloud deployment and monitoring.

## Pipeline
git push -> tests (GitHub Actions) -> image pushed to AWS ECR -> deploy over SSH to EC2 -> containers restart

## Stack
Docker, Docker Compose, GitHub Actions, AWS (ECR, EC2), Prometheus, Grafana

## Screenshots
![App](screenshots/app.png)
![Pipeline](screenshots/pipeline.png)
![Dashboard](screenshots/grafana.png)

## What I'd improve
- Terraform for the infrastructure
- HTTPS
- AWS Systems Manager instead of open SSH for deploys
- Grafana alerts on error rate