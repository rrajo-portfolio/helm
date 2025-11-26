# Portfolio Helm Charts

## Purpose
Collection of Kubernetes manifests packaged as Helm charts so the portfolio can be deployed consistently on any cluster. The directory illustrates how each microservice, gateway, and shared dependency becomes a parametrized release that mirrors the Docker Compose experience.

## Technology Focus
- Individual charts for catalog, users, orders, gateway, and notification services to reinforce independent deployment lifecycles.
- Dedicated chart for the Angular SPA so the UI can be deployed alongside the backend and wired through environment-aware runtime configuration.
- `portfolio-infra` chart bundling stateful components such as databases, Keycloak, Kafka, Elasticsearch, Prometheus, Grafana, and Mailhog.
- `portfolio-stack` umbrella chart that wires backend services and the gateway together, demonstrating how umbrella releases coordinate image tags and environment settings.
- Shared `values` overlays and helper scripts that document the knobs teams tune when promoting from local clusters (k3d or Minikube) to managed Kubernetes environments.

## Ingress & Port Forwarding
- Gateway and frontend charts ship with Ingress resources that default to the `nginx` class and wildcard-friendly hosts (`gateway.localtest.me`, `frontend.localtest.me`). Keycloak runs behind the gateway, so the browser always uses the proxied URL.
- To reach the full stack without exposing LoadBalancers, port-forward the ingress controller:  
  `kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80`
- Once the forward is active, open `http://frontend.localtest.me:8080` for the SPA and `http://gateway.localtest.me:8080` for APIs/Keycloak (`/auth`). The `localtest.me` domain resolves to `127.0.0.1`, so no hosts-file edits are required.
