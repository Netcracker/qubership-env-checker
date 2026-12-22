# Qubership Environment Checker

[![Build](https://img.shields.io/github/actions/workflow/status/Netcracker/qubership-env-checker/build.yaml?branch=main&style=flat-square)](https://github.com/Netcracker/qubership-env-checker/actions/workflows/build.yaml)
[![Docker](https://img.shields.io/badge/docker-ghcr.io-blue?style=flat-square)](https://github.com/Netcracker/qubership-env-checker/pkgs/container/qubership-env-checker)
[![Release](https://img.shields.io/github/v/release/Netcracker/qubership-env-checker?style=flat-square)](https://github.com/Netcracker/qubership-env-checker/releases)
[![Docs](https://img.shields.io/badge/docs-available-green?style=flat-square)](docs/InstallationGuide.md)

An independent microservice designed to validate Kubernetes or OpenShift environments in the cloud. Built on Jupyter ecosystem (JupyterLab + JupyterHub), this environment checker inspects infrastructure, Kubernetes entities, labels, annotations, variables, and more. It generates detailed reports that can be sent to storage or monitoring systems for identifying and troubleshooting environment issues.

## Features

- **Environment Validation**: Comprehensive validation of Kubernetes and OpenShift environments
- **Infrastructure Inspection**: Analyze Kubernetes entities, labels, annotations, and variables
- **Detailed Reporting**: Generate comprehensive reports for troubleshooting and monitoring
- **Flexible Deployment Modes**: Two distinct operational modes for different environments
- **Real-time Debugging**: Interactive environment analysis through Jupyter-based interface
- **Automated Execution**: Job-based execution for production environments
- **Authentication Integration**: OAuth2/Keycloak integration for secure access in non-production
- **Cloud-Native**: Designed specifically for cloud Kubernetes deployments

## Deployment Modes

The env-checker supports two operational modes:

### 🔧 Non-Production Mode

- **Interactive UI**: Full Jupyter interface (JupyterLab + JupyterHub) for real-time debugging
- **OAuth2 Authentication**: Secure web access via Keycloak/IDP integration
- **Architecture**: `OAuth2 Proxy` → `Ingress` → `Service` → `Env-Checker Pod`

### 🔒 Production Mode

- **Job-based Execution**: Automated validation via Kubernetes Jobs/CronJobs
- **UI access**: The chart omits the Env Checker Service and Ingress.
- **Architecture**: `Kubernetes Job` → `Env-Checker Pod`

> Interactive users can run commands with the pod's service account permissions.
> Grant only the access your checks need.

## Requirements

| Component  | Requirement | Version |
| ---------- | ----------- | ------- |
| Kubernetes | Mandatory   | 1.21+   |
| Helm       | Mandatory   | 3.0+    |
| Docker     | Optional    | 20.0+   |

> **Note**: This service installs last stable kubectl version internally. Ensure compatibility with your cluster version.

## Installation

### Quick Start

```bash
# Non-production mode with the UI
helm upgrade --install qubership-env-checker \
    --namespace=env-checker --create-namespace \
    charts/env-checker

# Production mode with a Job
helm upgrade --install qubership-env-checker \
    --namespace=env-checker --create-namespace \
    --set PRODUCTION_MODE=true \
    --set ENVIRONMENT_CHECKER_JOB_COMMAND="python /scripts/validate.py" \
    charts/env-checker
```

For detailed installation instructions, hardware requirements, and advanced configuration, see the [Installation Guide](docs/InstallationGuide.md).

### Kubernetes API permissions

Env Checker can inspect resources across all namespaces in a cluster. The chart creates a service account.
A cluster administrator grants access based on the Kubernetes API calls made by your notebooks and scripts,
including those loaded from external repositories.

See the [RBAC guide](docs/InstallationGuide.md#kubernetes-api-permissions) for a cluster-wide read-only example,
namespace-specific access, and guidance on existing `view` bindings. If your checks and namespace validation
do not need the Kubernetes API, set `serviceAccount.automountToken=false`.

## Usage

**Non-Production Mode**: Access Jupyter UI via browser, create/run notebooks interactively
**Production Mode**: Pre-built validation scripts run as Kubernetes Jobs/CronJobs

**Access UI** (Non-Production only):

```bash
kubectl port-forward svc/env-checker 8888:8888 -n env-checker
# Then open http://localhost:8888
```

## Configuration

| Parameter                                | Mode     | Mandatory | Default     | Description                                                                            |
| ---------------------------------------- | -------- | --------- | ----------- | -------------------------------------------------------------------------------------- |
| `PRODUCTION_MODE`                        | Both     | No        | `false`     | Controls deployment mode                                                               |
| `CLOUD_PUBLIC_HOST`                      | Non-Prod | No        | `qubership` | Public host for Ingress (set real domain if using Ingress)                             |
| `OPS_IDP_URL`                            | Non-Prod | No        | -           | Keycloak URL (enables OAuth2)                                                          |
| `ENVCHECKER_KEYCLOACK_*`                 | Non-Prod | No        | -           | Keycloak credentials (required if OAuth2 enabled)                                      |
| `ENVIRONMENT_CHECKER_UI_ACCESS_TOKEN`    | Non-Prod | No        | *auto*      | UI access token                                                                        |
| `READONLY_CONTAINER_FILE_SYSTEM_ENABLED` | Non-Prod | No        | `true`      | `false` makes the env-checker root filesystem writable; production is always read-only |
| `ENVIRONMENT_CHECKER_JOB_COMMAND`        | Prod     | Yes       | -           | Job execution command                                                                  |
| `ENVIRONMENT_CHECKER_CRON_*`             | Prod     | No        | -           | CronJob settings                                                                       |

> **Note**: Namespace is set via `--namespace`, not `--set NAMESPACE`

### OpenShift Configuration

For OpenShift deployments, set:

```yaml
PAAS_PLATFORM: OPENSHIFT
CHOWN_HOME: "yes"
CHOWN_HOME_OPTS: "-R"
```

With `PAAS_PLATFORM: OPENSHIFT` the chart requests no `runAsUser`, so the security context constraints assign a UID from
the namespace range. The image supports an arbitrary UID: its files are group-`root` and world-readable, and every
writable path is a volume.

See the complete parameter reference in the [Installation Guide](docs/InstallationGuide.md).

## API Reference

The env-checker utilizes the Jupyter Server API (v2.0+) without extensions. For detailed API documentation, refer to the [Jupyter Server API documentation](https://jupyter-server.readthedocs.io/en/latest/developers/rest-api.html).

## Architecture

```mermaid
flowchart TB
    subgraph "Non-Production Mode"
        A([User]) --> B[OAuth2 Proxy]
        B --> C[Ingress]
        C --> D[Service]
        D --> E[Env-Checker Pod<br/>Jupyter UI]
        E --> F[(Kubernetes API)]
    end

    subgraph "Production Mode"
        I[Kubernetes Job] --> J[Env-Checker Pod<br/>Headless]
        J --> K[(Kubernetes API)]
    end

    F --> N[(Environment Resources)]
    K --> N
```

## Testing

**Verify deployment:**

```bash
kubectl get pods -n env-checker
kubectl logs -l app.kubernetes.io/name=env-checker -n env-checker
```

After applying the cluster-wide example, verify access from the non-production Deployment.

```bash
kubectl exec -n env-checker deployment/env-checker -- kubectl get namespaces -o name
kubectl exec -n env-checker deployment/env-checker -- kubectl get pods --all-namespaces -o name
```

See the [smoke test](docs/InstallationGuide.md#smoke-test-scenario) for troubleshooting steps.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

See also:

- [Code of Conduct](CODE-OF-CONDUCT.md)
- [Security Policy](SECURITY.md)
