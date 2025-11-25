# Portfolio Helm Charts

## Purpose
Collection of Kubernetes manifests packaged as Helm charts so the portfolio can be deployed consistently on any cluster. The directory illustrates how each microservice, gateway, and shared dependency becomes a parametrized release that mirrors the Docker Compose experience.

## Technology Focus
- Individual charts for catalog, users, orders, gateway, and notification services to reinforce independent deployment lifecycles.
- `portfolio-infra` chart bundling stateful components such as databases, Keycloak, Kafka, Elasticsearch, Prometheus, Grafana, and Mailhog.
- `portfolio-stack` umbrella chart that wires backend services and the gateway together, demonstrating how umbrella releases coordinate image tags and environment settings.
- Shared `values` overlays and helper scripts that document the knobs teams tune when promoting from local clusters (k3d or Minikube) to managed Kubernetes environments.
