# Containers on AWS ECS Fargate

**Status: draft** · 10 Dec 2026

The API, the worker and the website run as Docker containers on ECS Fargate in the AWS Paris region, behind a load balancer, with PostgreSQL on RDS. There are no servers to patch, and the containers are the same ones that run locally.

## Considered options
- **Lambda:** costs next to nothing at low traffic, but the first request after a quiet period is slow (cold start), and it differs more from local development.
- **One server** (Lightsail or EC2) with Docker Compose: the cheapest, but patched and run by hand, with no failover and no automatic scaling.

## Consequences
The load balancer and network pieces cost a fixed amount each month, even without traffic.
