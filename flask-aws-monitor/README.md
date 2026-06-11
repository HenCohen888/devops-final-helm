# Flask AWS Monitor Helm Chart

This Helm chart deploys the Flask AWS Monitor application to Kubernetes.

## Components

- `Chart.yaml` - chart metadata
- `values.yaml` - default values
- `templates/deployment.yaml` - Kubernetes Deployment
- `templates/service.yaml` - Kubernetes Service

## Default Configuration

- Image: `hencohen888/flask-aws-monitor:latest`
- Replicas: 1
- Service type: NodePort
- Service port: 80
- Target port: 5001
- NodePort: 30080

## Required Secret

The chart expects a Kubernetes Secret named:

```text
aws-credentials